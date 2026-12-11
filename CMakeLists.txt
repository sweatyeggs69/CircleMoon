cmake_minimum_required(VERSION 3.24)
# Windows: static MSVC runtime so CircleMoon.exe runs without installing the VC++ redistributable.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE STRING "")
if(APPLE AND NOT CMAKE_OSX_DEPLOYMENT_TARGET)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version")
endif()

project(circlemoon LANGUAGES C CXX VERSION 1.4.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(MSVC)
    add_compile_options(/utf-8)
    add_compile_definitions(_CRT_SECURE_NO_WARNINGS NOMINMAX)
endif()

option(CIRCLEMOON_FETCH_SDL "Download and build SDL3 if it is not installed" ON)
option(CIRCLEMOON_BUILD_TESTS "Build headless tests" ON)
option(CIRCLEMOON_BUILD_TOOLS "Build analysis tools (circlemoon_disasm, needs Capstone)" ON)
option(CIRCLEMOON_MACOS_BUNDLE "Build CircleMoon.app (and the `dmg` target) on macOS" OFF)
option(CIRCLEMOON_VENDOR_SDL "Always build SDL3 from source (static) instead of using a system install" OFF)
option(CIRCLEMOON_PACKAGE "Add packaging targets (Windows zip, Linux AppDir install)" OFF)

# App icon renderer: the CM mark (placeholder artwork) on a rounded tile; used for the macOS .icns, Windows .ico
# and the Linux icon. Reads the logo with stb_image (public domain, pinned).
include(FetchContent)
FetchContent_Declare(stb
    GIT_REPOSITORY https://github.com/nothings/stb.git
    GIT_TAG 4e9b368bfc071e97206ea5c6adba68dd0cbf8897)
FetchContent_MakeAvailable(stb)
add_executable(circlemoon_icon tools/circlemoon_icon/main.cpp)
target_include_directories(circlemoon_icon SYSTEM PRIVATE ${stb_SOURCE_DIR})
target_compile_definitions(circlemoon_icon PRIVATE CIRCLEMOON_ICON_LOGO="${PROJECT_SOURCE_DIR}/assets/icon/circlemoon-mark.png")
set_property(TARGET circlemoon_icon APPEND PROPERTY OBJECT_DEPENDS "${PROJECT_SOURCE_DIR}/assets/icon/circlemoon-mark.png")

# Core: ROM loading and verification. No SDL dependency, so it can be tested headless.
add_library(circlemoon_core STATIC
    src/rom.cpp
    src/sha1.cpp
)
target_include_directories(circlemoon_core PUBLIC src)
if(MSVC)
    target_compile_options(circlemoon_core PRIVATE /W4)
else()
    target_compile_options(circlemoon_core PRIVATE -Wall -Wextra -Wpedantic)
endif()

# Save import/export and backups (no SDL).
add_library(circlemoon_saves STATIC src/app/save_import.cpp src/app/fsutil.cpp)
target_include_directories(circlemoon_saves PUBLIC src)
if(WIN32)
    target_link_libraries(circlemoon_saves PUBLIC shell32 ole32 uuid)
endif()
if(NOT MSVC)
    target_compile_options(circlemoon_saves PRIVATE -Wall -Wextra)
endif()

# Save state slots (no SDL). Uses the system zlib when present (macOS/Linux); otherwise states
# are stored uncompressed.
add_library(circlemoon_states STATIC src/app/states.cpp)
target_include_directories(circlemoon_states PUBLIC src)
target_link_libraries(circlemoon_states PUBLIC circlemoon_gba circlemoon_saves)
target_compile_definitions(circlemoon_states PRIVATE CIRCLEMOON_VERSION="${PROJECT_VERSION}")
find_package(ZLIB QUIET)
if(ZLIB_FOUND)
    target_link_libraries(circlemoon_states PRIVATE ZLIB::ZLIB)
    target_compile_definitions(circlemoon_states PRIVATE CIRCLEMOON_HAVE_ZLIB=1)
endif()
if(NOT MSVC)
    target_compile_options(circlemoon_states PRIVATE -Wall -Wextra)
endif()

# Updates from GitHub Releases: versions, release JSON, SHA-256, zip unpacking. No SDL.
add_library(circlemoon_update_core STATIC src/update/sha256.cpp src/update/update_core.cpp)
target_include_directories(circlemoon_update_core PUBLIC src)
if(ZLIB_FOUND)
    target_link_libraries(circlemoon_update_core PRIVATE ZLIB::ZLIB)
    target_compile_definitions(circlemoon_update_core PRIVATE CIRCLEMOON_HAVE_ZLIB=1)
endif()
if(MSVC)
    target_compile_options(circlemoon_update_core PRIVATE /W4)
else()
    target_compile_options(circlemoon_update_core PRIVATE -Wall -Wextra)
endif()

# Pixel-art upscaling filters: xBRZ (GPL-3.0) and HQx (LGPL-2.1+). See third_party/README.md.
add_library(scalers STATIC
    third_party/xbrz/xbrz.cpp
    third_party/hqx/hq2x.c
    third_party/hqx/hq3x.c
    third_party/hqx/hq4x.c)
target_include_directories(scalers SYSTEM PUBLIC third_party/xbrz third_party/hqx)
set_target_properties(scalers PROPERTIES C_STANDARD 99)
if(MSVC)
    target_compile_options(scalers PRIVATE /W0)
else()
    target_compile_options(scalers PRIVATE -w)
endif()

# Display post-processing (scaling layout, GBA colors, frame blending, overlays, upscaling
# filters). No SDL.
find_package(Threads REQUIRED)
add_library(circlemoon_display STATIC src/options/display.cpp src/options/upscale.cpp)
target_include_directories(circlemoon_display PUBLIC src)
target_link_libraries(circlemoon_display PRIVATE scalers Threads::Threads)
if(MSVC)
    target_compile_options(circlemoon_display PRIVATE /W4)
else()
    target_compile_options(circlemoon_display PRIVATE -Wall -Wextra -Wpedantic)
endif()

# GBA runtime (interpreter, PPU, APU, BIOS HLE). No SDL dependency.
add_library(circlemoon_gba STATIC
    src/gba/apu.cpp
    src/gba/bios.cpp
    src/gba/bus.cpp
    src/gba/cpu.cpp
    src/gba/ppu.cpp
    src/gba/state.cpp
    src/gba/system.cpp
    src/gba/wide_level.cpp
)
target_include_directories(circlemoon_gba PUBLIC src)
if(MSVC)
    target_compile_options(circlemoon_gba PRIVATE /W4)
else()
    target_compile_options(circlemoon_gba PRIVATE -Wall -Wextra)
endif()

# SDL3: use a system install if present (brew install sdl3, pacman -S sdl3, vcpkg), else fetch it.
if(NOT CIRCLEMOON_VENDOR_SDL)
    find_package(SDL3 CONFIG QUIET)
endif()
if(NOT SDL3_FOUND AND CIRCLEMOON_FETCH_SDL)
    include(FetchContent)
    set(SDL_SHARED OFF CACHE BOOL "" FORCE)
    set(SDL_STATIC ON CACHE BOOL "" FORCE)
    set(SDL_TEST_LIBRARY OFF CACHE BOOL "" FORCE)
    FetchContent_Declare(SDL3
        GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
        GIT_TAG release-3.2.26
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(SDL3)
endif()

if(TARGET SDL3::SDL3)
    # Dear ImGui (core + SDL3 platform + SDL_Renderer3 backends), pinned.
    include(FetchContent)
    FetchContent_Declare(imgui_src
        GIT_REPOSITORY https://github.com/ocornut/imgui.git
        GIT_TAG v1.91.8
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(imgui_src)
    add_library(imgui STATIC
        ${imgui_src_SOURCE_DIR}/imgui.cpp
        ${imgui_src_SOURCE_DIR}/imgui_draw.cpp
        ${imgui_src_SOURCE_DIR}/imgui_tables.cpp
        ${imgui_src_SOURCE_DIR}/imgui_widgets.cpp
        ${imgui_src_SOURCE_DIR}/imgui_demo.cpp
        ${imgui_src_SOURCE_DIR}/backends/imgui_impl_sdl3.cpp
        ${imgui_src_SOURCE_DIR}/backends/imgui_impl_sdlrenderer3.cpp
    )
    target_include_directories(imgui PUBLIC ${imgui_src_SOURCE_DIR} ${imgui_src_SOURCE_DIR}/backends)
    target_link_libraries(imgui PUBLIC SDL3::SDL3)

    # RetroAchievements: rcheevos (MIT) for the rc_client runtime, and stb_image (public domain)
    # to decode PNG badges. Both pinned; built from source as plain C/C++ files.
    FetchContent_Declare(rcheevos
        GIT_REPOSITORY https://github.com/RetroAchievements/rcheevos.git
        GIT_TAG v12.5.0
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(rcheevos)
    set(rc ${rcheevos_SOURCE_DIR}/src)
    add_library(rcheevos STATIC
        ${rc}/rc_client.c ${rc}/rc_compat.c ${rc}/rc_util.c ${rc}/rc_version.c
        ${rc}/rapi/rc_api_common.c ${rc}/rapi/rc_api_info.c ${rc}/rapi/rc_api_runtime.c ${rc}/rapi/rc_api_user.c
        ${rc}/rcheevos/alloc.c ${rc}/rcheevos/condition.c ${rc}/rcheevos/condset.c ${rc}/rcheevos/consoleinfo.c
        ${rc}/rcheevos/format.c ${rc}/rcheevos/lboard.c ${rc}/rcheevos/memref.c ${rc}/rcheevos/operand.c
        ${rc}/rcheevos/rc_validate.c ${rc}/rcheevos/richpresence.c ${rc}/rcheevos/runtime.c
        ${rc}/rcheevos/runtime_progress.c ${rc}/rcheevos/trigger.c ${rc}/rcheevos/value.c
        ${rc}/rhash/md5.c)
    target_include_directories(rcheevos PUBLIC ${rcheevos_SOURCE_DIR}/include ${rc})
    target_include_directories(rcheevos SYSTEM PUBLIC ${stb_SOURCE_DIR})
    set_target_properties(rcheevos PROPERTIES C_STANDARD 99)

    # Options panel (owned by the options work; display.* / input.* settings).
    add_library(circlemoon_options STATIC
        src/options/options_panel.cpp
        src/options/presenter.cpp
        src/options/input.cpp
        src/options/menu_pad.cpp
    )
    target_include_directories(circlemoon_options PUBLIC src)
    target_link_libraries(circlemoon_options PUBLIC imgui circlemoon_display circlemoon_app circlemoon_states SDL3::SDL3)

    # App layer: settings, launcher UI. Uses SDL (pref path, dialogs).
    add_library(circlemoon_app STATIC
        src/app/config.cpp
    )
    target_include_directories(circlemoon_app PUBLIC src)
    target_link_libraries(circlemoon_app PUBLIC SDL3::SDL3)

    # Launcher: first-run ROM setup, themed menu, shortcuts, game session. The DM Sans font
    # (SIL OFL) and a few Lucide icons (ISC), both in assets/fonts, are compiled in.
    set(circlemoon_font_cpp "")
    foreach(pair "dmsans_regular;DMSans-Regular.ttf" "dmsans_semibold;DMSans-SemiBold.ttf"
                 "dmsans_bold;DMSans-Bold.ttf" "lucide_icons;lucide-icons.ttf")
        list(GET pair 0 name)
        list(GET pair 1 file)
        set(out "${CMAKE_CURRENT_BINARY_DIR}/font_${name}.cpp")
        add_custom_command(OUTPUT "${out}"
            COMMAND "${CMAKE_COMMAND}" -DINPUT=${PROJECT_SOURCE_DIR}/assets/fonts/${file}
                    -DOUTPUT=${out} -DSYMBOL=circlemoon_font_${name} -P ${PROJECT_SOURCE_DIR}/cmake/embed.cmake
            DEPENDS assets/fonts/${file} cmake/embed.cmake
            COMMENT "Embedding ${file}")
        list(APPEND circlemoon_font_cpp "${out}")
    endforeach()
    # The CircleMoon wordmark on the launcher card (assets/logo/circlemoon-logo.png, original artwork).
    # Always embedded: an optional EXISTS check was only evaluated at configure time, so build
    # folders configured before the file was added never picked it up.
    set(out "${CMAKE_CURRENT_BINARY_DIR}/image_logo.cpp")
    add_custom_command(OUTPUT "${out}"
        COMMAND "${CMAKE_COMMAND}" -DINPUT=${PROJECT_SOURCE_DIR}/assets/logo/circlemoon-logo.png -DOUTPUT=${out}
                -DSYMBOL=circlemoon_image_logo -P ${PROJECT_SOURCE_DIR}/cmake/embed.cmake
        DEPENDS assets/logo/circlemoon-logo.png cmake/embed.cmake
        COMMENT "Embedding the CircleMoon logo")
    list(APPEND circlemoon_font_cpp "${out}")
    # The app icon (512x512, rendered by circlemoon_icon), written into the shortcuts the launcher
    # creates so they carry the CircleMoon icon even from a plain build/circlemoon.
    set(icon_png "${CMAKE_CURRENT_BINARY_DIR}/circlemoon-icon-512.png")
    set(out "${CMAKE_CURRENT_BINARY_DIR}/image_icon.cpp")
    add_custom_command(OUTPUT "${out}"
        COMMAND circlemoon_icon --png 512 "${icon_png}"
        COMMAND "${CMAKE_COMMAND}" -DINPUT=${icon_png} -DOUTPUT=${out}
                -DSYMBOL=circlemoon_image_icon -P ${PROJECT_SOURCE_DIR}/cmake/embed.cmake
        DEPENDS circlemoon_icon cmake/embed.cmake
        COMMENT "Embedding the CircleMoon app icon")
    list(APPEND circlemoon_font_cpp "${out}")
    # License texts compiled in (shown in F1 > About and by --licenses).
    foreach(pair "license;LICENSE" "notices;THIRD_PARTY_NOTICES.md" "dmsans_ofl;assets/fonts/DMSans-OFL.txt" "gpl3;third_party/xbrz/License.txt" "whatsnew;WHATSNEW.md")
        list(GET pair 0 name)
        list(GET pair 1 file)
        set(out "${CMAKE_CURRENT_BINARY_DIR}/text_${name}.cpp")
        add_custom_command(OUTPUT "${out}"
            COMMAND "${CMAKE_COMMAND}" -DINPUT=${PROJECT_SOURCE_DIR}/${file} -DOUTPUT=${out}
                    -DSYMBOL=circlemoon_text_${name} -P ${PROJECT_SOURCE_DIR}/cmake/embed.cmake
            DEPENDS ${file} cmake/embed.cmake
            COMMENT "Embedding ${file}")
        list(APPEND circlemoon_font_cpp "${out}")
    endforeach()
    # "What's new" notes, parsed separately so the tests can check them without SDL.
    add_library(circlemoon_whats_new STATIC src/app/whats_new.cpp)
    target_include_directories(circlemoon_whats_new PUBLIC src)
    add_library(circlemoon_launcher STATIC
        src/app/achievements.cpp
        src/app/credentials.cpp
        src/app/http.cpp
        src/app/app.cpp
        src/app/platform.cpp
        src/app/theme.cpp
        src/app/theme_colors.cpp
        src/app/licenses.cpp
        src/app/toast.cpp
        ${circlemoon_font_cpp}
    )
    target_include_directories(circlemoon_launcher PUBLIC src)
    target_link_libraries(circlemoon_launcher PUBLIC circlemoon_whats_new circlemoon_options circlemoon_gba circlemoon_core circlemoon_saves circlemoon_states imgui SDL3::SDL3)
    target_link_libraries(circlemoon_launcher PRIVATE rcheevos)
    target_compile_definitions(circlemoon_launcher PRIVATE CIRCLEMOON_VERSION="${PROJECT_VERSION}")
    if(APPLE)
        target_link_libraries(circlemoon_launcher PRIVATE "-framework Security" "-framework CoreFoundation")
    elseif(WIN32)
        target_link_libraries(circlemoon_launcher PRIVATE winhttp advapi32)
    else()
        find_package(Threads REQUIRED)
        target_link_libraries(circlemoon_launcher PRIVATE ${CMAKE_DL_LIBS} Threads::Threads)
    endif()
    if(NOT MSVC)
        target_compile_options(circlemoon_launcher PRIVATE -Wall -Wextra)
    endif()

    # In-app updater: downloads (WinHTTP / curl), install per OS, and its settings tab.
    add_library(circlemoon_updater STATIC src/update/http.cpp src/update/updater.cpp src/update/update_ui.cpp)
    target_include_directories(circlemoon_updater PUBLIC src)
    target_link_libraries(circlemoon_updater PUBLIC circlemoon_update_core circlemoon_app imgui SDL3::SDL3)
    target_compile_definitions(circlemoon_updater PUBLIC CIRCLEMOON_VERSION="${PROJECT_VERSION}")
    if(WIN32)
        target_link_libraries(circlemoon_updater PRIVATE winhttp)
    endif()
    if(NOT MSVC)
        target_compile_options(circlemoon_updater PRIVATE -Wall -Wextra)
    endif()
    target_link_libraries(circlemoon_launcher PUBLIC circlemoon_updater)

    add_executable(circlemoon src/main.cpp)
    if(WIN32)
        # GUI program (no console window), CircleMoon.exe with the app icon and version info.
        set(circlemoon_ico "${CMAKE_CURRENT_BINARY_DIR}/circlemoon.ico")
        add_custom_command(OUTPUT "${circlemoon_ico}" COMMAND circlemoon_icon --ico "${circlemoon_ico}" DEPENDS circlemoon_icon
                           COMMENT "Rendering circlemoon.ico")
        configure_file(packaging/windows/circlemoon.rc.in "${CMAKE_CURRENT_BINARY_DIR}/circlemoon.rc" @ONLY)
        target_sources(circlemoon PRIVATE "${CMAKE_CURRENT_BINARY_DIR}/circlemoon.rc" "${circlemoon_ico}")
        set_target_properties(circlemoon PROPERTIES WIN32_EXECUTABLE TRUE OUTPUT_NAME CircleMoon)
        target_link_libraries(circlemoon PRIVATE ole32 shell32 uuid)
    endif()
    target_link_libraries(circlemoon PRIVATE circlemoon_launcher circlemoon_core circlemoon_gba circlemoon_options imgui SDL3::SDL3)
    if(APPLE AND CIRCLEMOON_MACOS_BUNDLE)
        include(cmake/MacBundle.cmake)
        circlemoon_configure_bundle(circlemoon)
    elseif(APPLE)
        # Plain (unbundled) build/circlemoon: embed an Info.plist so the menu bar says CircleMoon, not circlemoon.
        set(circlemoon_plist "${CMAKE_CURRENT_BINARY_DIR}/circlemoon-embedded-Info.plist")
        file(WRITE "${circlemoon_plist}" "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n"
            "<!DOCTYPE plist PUBLIC \"-//Apple//DTD PLIST 1.0//EN\" \"http://www.apple.com/DTDs/PropertyList-1.0.dtd\">\n"
            "<plist version=\"1.0\"><dict>\n"
            "<key>CFBundleName</key><string>CircleMoon</string>\n"
            "<key>CFBundleDisplayName</key><string>CircleMoon</string>\n"
            "<key>CFBundleShortVersionString</key><string>${PROJECT_VERSION}</string>\n"
            "</dict></plist>\n")
        target_link_options(circlemoon PRIVATE "LINKER:-sectcreate,__TEXT,__info_plist,${circlemoon_plist}")
        set_property(TARGET circlemoon APPEND PROPERTY LINK_DEPENDS "${circlemoon_plist}")
    endif()
    if(CIRCLEMOON_PACKAGE AND WIN32)
        # Release file: the single self-contained CircleMoon.exe (static runtime, SDL, zlib; licenses
        # embedded, see F1 > About and --licenses), copied under its release name.
        set(circlemoon_release_exe "${CMAKE_CURRENT_BINARY_DIR}/CircleMoon-${PROJECT_VERSION}-Windows-x64.exe")
        add_custom_target(package_exe
            COMMAND "${CMAKE_COMMAND}" -E copy "$<TARGET_FILE:circlemoon>" "${circlemoon_release_exe}"
            DEPENDS circlemoon
            COMMENT "Building ${circlemoon_release_exe}"
            VERBATIM)
    endif()
    if(CIRCLEMOON_PACKAGE AND UNIX AND NOT APPLE)
        # Portable Linux binary: static libstdc++/libgcc; SDL is static and loads X11/Wayland/
        # ALSA/PulseAudio/PipeWire at runtime. Installed into an AppDir by the workflow.
        target_link_options(circlemoon PRIVATE -static-libstdc++ -static-libgcc)
        set(circlemoon_png "${CMAKE_CURRENT_BINARY_DIR}/circlemoon.png")
        add_custom_command(OUTPUT "${circlemoon_png}" COMMAND circlemoon_icon --png 256 "${circlemoon_png}" DEPENDS circlemoon_icon
                           COMMENT "Rendering circlemoon.png")
        add_custom_target(circlemoon_linux_icon ALL DEPENDS "${circlemoon_png}")
        install(TARGETS circlemoon RUNTIME DESTINATION bin)
        install(FILES packaging/linux/circlemoon.desktop DESTINATION share/applications)
        install(FILES "${circlemoon_png}" DESTINATION share/icons/hicolor/256x256/apps)
        install(FILES LICENSE THIRD_PARTY_NOTICES.md packaging/README-Linux.txt DESTINATION share/doc/circlemoon)
        install(FILES assets/fonts/DMSans-OFL.txt assets/fonts/Lucide-LICENSE.txt DESTINATION share/doc/circlemoon)
        install(FILES third_party/xbrz/License.txt DESTINATION share/doc/circlemoon RENAME GPL-3.0.txt)
    endif()
else()
    message(WARNING "SDL3 not found and CIRCLEMOON_FETCH_SDL is OFF: only building circlemoon_core")
endif()

if(CIRCLEMOON_BUILD_TESTS)
    enable_testing()
    add_executable(circlemoon_romcheck tests/romcheck.cpp)
    target_link_libraries(circlemoon_romcheck PRIVATE circlemoon_core)
    add_test(NAME sha1_selftest COMMAND circlemoon_romcheck --selftest)
    add_test(NAME rom_dump_cleanup COMMAND circlemoon_romcheck --dumps)
    add_executable(circlemoon_display_test tests/display_test.cpp)
    target_link_libraries(circlemoon_display_test PRIVATE circlemoon_display)
    add_test(NAME display_options COMMAND circlemoon_display_test)
    add_executable(circlemoon_whats_new_test tests/whats_new_test.cpp)
    target_link_libraries(circlemoon_whats_new_test PRIVATE circlemoon_whats_new)
    add_test(NAME whats_new COMMAND circlemoon_whats_new_test)
    add_executable(circlemoon_save_test tests/save_import_test.cpp)
    target_link_libraries(circlemoon_save_test PRIVATE circlemoon_saves)
    add_test(NAME save_import COMMAND circlemoon_save_test)
    add_executable(circlemoon_states_test tests/states_test.cpp)
    target_link_libraries(circlemoon_states_test PRIVATE circlemoon_states)
    add_test(NAME save_state_slots COMMAND circlemoon_states_test)
    add_executable(circlemoon_rewind_test tests/rewind_test.cpp)
    target_include_directories(circlemoon_rewind_test PRIVATE src)
    add_test(NAME rewind_history COMMAND circlemoon_rewind_test)
    add_executable(circlemoon_cheats_test tests/cheats_test.cpp)
    target_include_directories(circlemoon_cheats_test PRIVATE src)
    add_test(NAME cheats COMMAND circlemoon_cheats_test)
    add_executable(circlemoon_rumble_test tests/rumble_test.cpp)
    target_include_directories(circlemoon_rumble_test PRIVATE src)
    add_test(NAME rumble COMMAND circlemoon_rumble_test)
    add_executable(circlemoon_update_test tests/update_test.cpp)
    target_link_libraries(circlemoon_update_test PRIVATE circlemoon_update_core)
    target_compile_definitions(circlemoon_update_test PRIVATE CIRCLEMOON_TEST_DATA="${PROJECT_SOURCE_DIR}/tests/data")
    add_test(NAME updates COMMAND circlemoon_update_test)
    add_executable(circlemoon_state_test tests/state_test.cpp)
    target_link_libraries(circlemoon_state_test PRIVATE circlemoon_gba circlemoon_core)
    # Uses the user's own ROM when it sits in the source folder (it is never committed).
    target_compile_definitions(circlemoon_state_test PRIVATE
        CIRCLEMOON_TEST_ROM="${PROJECT_SOURCE_DIR}/Circle of the Moon.gba"
        CIRCLEMOON_TEST_BIOS="${PROJECT_SOURCE_DIR}/gba_bios.bin")
    add_test(NAME save_state_determinism COMMAND circlemoon_state_test)
    set_tests_properties(save_state_determinism PROPERTIES SKIP_RETURN_CODE 77)
    if(TARGET circlemoon_launcher)
        # RetroAchievements glue against canned server replies (offline).
        add_executable(circlemoon_achievements_test tests/achievements_test.cpp)
        target_link_libraries(circlemoon_achievements_test PRIVATE circlemoon_launcher rcheevos)
        add_test(NAME achievements COMMAND circlemoon_achievements_test)
        # Controller bindings driven through a virtual SDL gamepad.
        add_executable(circlemoon_input_test tests/input_test.cpp)
        target_link_libraries(circlemoon_input_test PRIVATE circlemoon_launcher)
        add_test(NAME input COMMAND circlemoon_input_test)
    endif()
endif()

# Analysis tools. Their output is derived from the ROM and goes to generated/ (gitignored).
if(CIRCLEMOON_BUILD_TOOLS)
    find_package(PkgConfig QUIET)
    if(PkgConfig_FOUND)
        pkg_check_modules(CAPSTONE IMPORTED_TARGET capstone>=5)
    endif()
    if(TARGET PkgConfig::CAPSTONE)
        add_executable(circlemoon_disasm tools/circlemoon_disasm/main.cpp)
        target_link_libraries(circlemoon_disasm PRIVATE circlemoon_core PkgConfig::CAPSTONE)
        if(NOT MSVC)
            target_compile_options(circlemoon_disasm PRIVATE -Wall -Wextra)
        endif()
    else()
        message(WARNING "Capstone not found via pkg-config: skipping circlemoon_disasm (brew install capstone pkgconf)")
    endif()
endif()
