cmake_minimum_required(VERSION 3.22.1)
# C as well as C++: the desktop player pulls in wayland protocol glue and
# audio_engine's vendored libraries, which are C. core/ alone needs only CXX,
# and enabling C costs a compiler check it would otherwise skip — worth it to
# have one project() rather than two.
project(video_player C CXX)

# ---- Bundled first-party libraries: submodules of THIS repository, named like their repos.
# src_VulkanCanvas brings src_VulkanFontEngine as its own submodule (git submodule update --init --recursive).
# src_VulkanCompute is not used by this player. Override with -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...
set(VK_CANVAS_DIR   "${CMAKE_CURRENT_LIST_DIR}/src_VulkanCanvas" CACHE PATH "src_VulkanCanvas (bundled submodule)")
set(FONT_ENGINE_DIR "${VK_CANVAS_DIR}/src_VulkanFontEngine"        CACHE PATH "src_VulkanFontEngine (bundled inside src_VulkanCanvas)")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# ---------------------------------------------------------------------------
# What this file is FOR.
#
# Android is the only host that builds a running player today, and it does not
# come through here: src_android_VideoPlayer/CMakeLists.txt is its entry point
# (it contains this repo as a submodule). This file exists so that video_core
# (the Matroska reader, the clock, the state machine) can be built and TESTED
# on a desktop, without a phone, an NDK, or a Vulkan device.
#
# That is not a stopgap. A container regression must be reproducible in one
# second on the machine you are typing on, and every rule in CLAUDE.md that
# keeps video_core free of OS headers exists to make this build possible. When a
# desktop HOST arrives later, it adds platform/linux/ and a gui/ target here;
# nothing about video_core changes.
# ---------------------------------------------------------------------------

if(NOT WIN32)
    add_compile_options(-Wall)
endif()

# ---------------------------------------------------------------------------
# video_core: the portable half of the player: Matroska, timing, state.
#
# Zero OS headers, zero Vulkan, zero Canvas. It parses, schedules and decides;
# it never decodes and never draws. If this target ever needs an OS library on
# its link line, something leaked in.
# ---------------------------------------------------------------------------
add_library(video_core STATIC
    src/ebml.cpp
    src/mkv.cpp
    src/demux.cpp
    src/clock.cpp
    src/audio_clock.cpp
    src/frame_period.cpp
    src/shader_colour.cpp
    src/player.cpp)
target_include_directories(video_core PUBLIC include)
if(MSVC)
    target_compile_options(video_core PRIVATE /W3 /utf-8)
else()
    target_compile_options(video_core PRIVATE -Wall -Wextra)
endif()

# The tests live in the sibling repository test_VideoPlayer, which builds this one as a subproject.
