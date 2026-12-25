# test-video-player: tests of the Video Player core (plain assert(), no framework).
# The program lives in a SIBLING repository (src-video-player); the documentation in another sibling
# (doc-video-player). Nothing is nested; override the paths with the cache variables.
#
#   cmake -S test-video-player -B build -G Ninja && cmake --build build && ctest --test-dir build
#
# src-video-player needs its submodules checked out (git submodule update --init --recursive) only for the
# desktop player (-DVP_BUILD_DESKTOP=ON, which also needs the sibling repositories src-vulkan-canvas-engine and
# src-vulkan-font-engine, or -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...). The default build is core only:
# no NDK, no GPU, no phone. The Android app is NOT built or tested from here.
cmake_minimum_required(VERSION 3.22)
project(video_player_tests LANGUAGES C CXX)

set(VP_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src-video-player" CACHE PATH
    "Path of the Video Player repository (src-video-player)")
set(VP_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc-video-player" CACHE PATH
    "Path of the Video Player documentation repository (doc-video-player)")

get_filename_component(VP_SRC_DIR "${VP_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
get_filename_component(VP_DOC_DIR "${VP_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${VP_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${VP_SRC_DIR}/core/src/mkv.cpp")
  message(FATAL_ERROR
    "test-video-player: the program (src-video-player) was not found at '${VP_SRC_DIR}'.\n"
    "Clone/place src-video-player next to test-video-player, or pass -DVP_SRC_DIR=/path/to/src-video-player.")
endif()
if(NOT EXISTS "${VP_DOC_DIR}/README.md")
  message(STATUS "test-video-player: doc-video-player not found at '${VP_DOC_DIR}' (no test needs it).")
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

# ---------------------------------------------------------------------------
# Tests: assert-based, Debug-only, no framework — the house convention. Each
# links the REAL sources it exercises and NOTHING else, which is the property
# worth protecting more than the assertions themselves.
# (Same target and test names as the monolith; they were in core/CMakeLists.txt.)
# ---------------------------------------------------------------------------
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    enable_testing()

    # The container, over a file the test writes itself. No player, no clock.
    add_executable(mkv_test tests/mkv_test.cc ${SRC}/core/src/ebml.cpp ${SRC}/core/src/mkv.cpp ${SRC}/core/src/demux.cpp)
    target_include_directories(mkv_test PRIVATE ${SRC}/core/include ${SRC}/core/src)

    # A/V sync arithmetic. Links clock.cpp ALONE — no demuxer, no file I/O.
    add_executable(clock_test tests/clock_test.cc ${SRC}/core/src/clock.cpp ${SRC}/core/src/audio_clock.cpp)
    target_include_directories(clock_test PRIVATE ${SRC}/core/include)

    # The frame-rate estimator, over timestamps that arrive out of order.
    add_executable(frame_period_test tests/frame_period_test.cc ${SRC}/core/src/frame_period.cpp)
    target_include_directories(frame_period_test PRIVATE ${SRC}/core/include)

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
