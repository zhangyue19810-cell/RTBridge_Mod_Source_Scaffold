cmake_minimum_required(VERSION 3.20)
project(rtbridge_native LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(rtbridge_native SHARED
    src/native_bridge.cpp
    src/scene_database.cpp
    src/vulkan_backend.cpp
    src/bvh_builder.cpp
    src/composite_pass.cpp
    src/denoiser_stub.cpp
    src/logging.cpp
)

target_include_directories(rtbridge_native PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)
