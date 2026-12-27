# test_VideoPlayer: tests of the Video Player core (plain assert(), no framework).
# The program lives in a SIBLING repository (src_VideoPlayer); the documentation in another sibling
# (doc_VideoPlayer). Nothing is nested; override the paths with the cache variables.
#
#   cmake -S test_VideoPlayer -B build -G Ninja && cmake --build build && ctest --test-dir build
#
# src_VideoPlayer needs its submodules checked out (git submodule update --init --recursive) only for the
# desktop player (-DVP_BUILD_DESKTOP=ON; src_VulkanCanvas and its src_VulkanFontEngine are bundled submodules of
# src_VideoPlayer, and the Wayland glue is glue/linux of this repository). The default build is core only:
# no NDK, no GPU, no phone. The Android app is NOT built or tested from here.
cmake_minimum_required(VERSION 3.22)
project(video_player_tests LANGUAGES C CXX)

set(VP_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src_VideoPlayer" CACHE PATH
    "Path of the Video Player repository (src_VideoPlayer)")
set(VP_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc_VideoPlayer" CACHE PATH
    "Path of the Video Player documentation repository (doc_VideoPlayer)")

get_filename_component(VP_SRC_DIR "${VP_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
get_filename_component(VP_DOC_DIR "${VP_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${VP_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${VP_SRC_DIR}/src/mkv.cpp")
  message(FATAL_ERROR
    "test_VideoPlayer: the program (src_VideoPlayer) was not found at '${VP_SRC_DIR}'.\n"
    "Clone/place src_VideoPlayer next to test_VideoPlayer, or pass -DVP_SRC_DIR=/path/to/src_VideoPlayer.")
endif()
if(NOT EXISTS "${VP_DOC_DIR}/README.md")
  message(STATUS "test_VideoPlayer: doc_VideoPlayer not found at '${VP_DOC_DIR}' (no test needs it).")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# The tests were Debug-only in the monolith; here Debug is simply the default for this repository.
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

# The program (video_core, and the desktop player when VP_BUILD_DESKTOP=ON) as a subproject.
add_subdirectory("${VP_SRC_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/program")
set(SRC "${VP_SRC_DIR}")

# ── The desktop player ─────────────────────────────────────────────────────
#
# Off unless the pieces are actually present, so the one-second `ctest` of
# core/ on any machine stays a one-second ctest. app_shell has had a complete
# Wayland Host all along; what was missing was a gui/ free of Android headers,
# which is now true, so this builds a real binary.
#
# It has no decoder yet — see desktop/CMakeLists.txt. Building it anyway is the
# point: a portability seam nothing compiles against stops being one.
find_package(PkgConfig QUIET)
set(_vp_desktop_ok OFF)
if(PkgConfig_FOUND AND NOT ANDROID AND NOT WIN32)
    pkg_check_modules(VP_WAYLAND QUIET wayland-client)
    pkg_check_modules(VP_VULKAN   QUIET vulkan)
    if(VP_WAYLAND_FOUND AND VP_VULKAN_FOUND)
        set(_vp_desktop_ok ON)
    endif()
endif()

# VceShaders.cmake defaults VCE_SLANGC to a Windows Vulkan SDK path, and
# android/app/build.gradle passes the right one explicitly. A desktop build had
# nowhere to get it and failed with exit 127 — "command not found" from a
# custom command, which names nothing. Look where the Linux package puts it.
if(_vp_desktop_ok AND NOT VCE_SLANGC)
    find_program(_vp_slangc NAMES slangc
                 HINTS /opt/shader-slang/bin $ENV{VULKAN_SDK}/bin)
    if(_vp_slangc)
        set(VCE_SLANGC ${_vp_slangc} CACHE FILEPATH "Path to slangc" FORCE)
    else()
        message(STATUS "VideoPlayer: desktop player off (no slangc; "
                       "pass -DVCE_SLANGC=/path/to/slangc)")
        set(_vp_desktop_ok OFF)
    endif()
endif()

# OFF by default even when the pieces are present.
#
# The desktop player is PARKED, not abandoned: it links and opens a window, and
# it has no decoder, so it plays nothing (see desktop/CMakeLists.txt and TODO.md).
# Building it by default would turn the root build — whose whole job is to make
# a container regression reproducible in one second, with no NDK and no GPU —
# into a full engine build including libusb and libFLAC. Turn it on
# deliberately:
#
#   cmake -B build/desktop -DVP_BUILD_DESKTOP=ON -DCMAKE_BUILD_TYPE=Release
option(VP_BUILD_DESKTOP "Build the desktop (Wayland) player" OFF)
if(VP_BUILD_DESKTOP AND NOT _vp_desktop_ok)
    message(FATAL_ERROR
        "VP_BUILD_DESKTOP is ON but the desktop player's prerequisites are "
        "missing (wayland-client, vulkan, slangc).")
endif()
if(VP_BUILD_DESKTOP)
    if(NOT EXISTS ${VK_CANVAS_DIR}/CMakeLists.txt)
        message(FATAL_ERROR
            "${VK_CANVAS_DIR} not found: run git submodule update --init --recursive, "
            "or pass -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...")
    endif()
    message(STATUS "VideoPlayer: building the desktop player")
    add_subdirectory(desktop)
else()
    message(STATUS "VideoPlayer: desktop player off (-DVP_BUILD_DESKTOP=ON to build it)")
endif()


# ---------------------------------------------------------------------------
# Tests: assert-based, Debug-only, no framework — the house convention. Each
# links the REAL sources it exercises and NOTHING else, which is the property
# worth protecting more than the assertions themselves.
# (Same target and test names as the monolith; they were in core/CMakeLists.txt.)
# ---------------------------------------------------------------------------
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    enable_testing()

    # The container, over a file the test writes itself. No player, no clock.
    add_executable(mkv_test tests/mkv_test.cc ${SRC}/src/ebml.cpp ${SRC}/src/mkv.cpp ${SRC}/src/demux.cpp)
    target_include_directories(mkv_test PRIVATE ${SRC}/include ${SRC}/src)

    # A/V sync arithmetic. Links clock.cpp ALONE — no demuxer, no file I/O.
    add_executable(clock_test tests/clock_test.cc ${SRC}/src/clock.cpp ${SRC}/src/audio_clock.cpp)
    target_include_directories(clock_test PRIVATE ${SRC}/include)

    # The frame-rate estimator, over timestamps that arrive out of order.
    add_executable(frame_period_test tests/frame_period_test.cc ${SRC}/src/frame_period.cpp)
    target_include_directories(frame_period_test PRIVATE ${SRC}/include)

    # mkvdump — point it at a REAL file and see what the parser makes of it.
    # A development instrument, not part of the player.
    add_executable(mkvdump tools/mkvdump.cpp)
    target_link_libraries(mkvdump PRIVATE video_core)
    if(NOT MSVC)
        target_compile_options(mkvdump PRIVATE -Wall)
    endif()

    foreach(_t mkv_test clock_test frame_period_test)
        if(MSVC)
            target_compile_options(${_t} PRIVATE /W3 /utf-8)
        else()
            target_compile_options(${_t} PRIVATE -Wall -Wextra)
        endif()
        add_test(NAME ${_t} COMMAND ${_t})
    endforeach()
endif()
