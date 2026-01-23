cmake_minimum_required(VERSION 3.16)
project(BankVault VERSION 1.0.0 LANGUAGES CXX)

# Set C++ standard to C++20
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Build with static libraries
set(BUILD_SHARED_LIBS OFF)

# Set default build type if not specified
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# Compiler flags for different build types
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    if(MSVC)
        add_compile_options(/W4 /d2guard4)
    else()
        add_compile_options(-Wall -Wextra -Wpedantic -g -O0)
    endif()
else()
    if(MSVC)
        add_compile_options(/W4 /O2)
    else()
        add_compile_options(-Wall -Wextra -Wpedantic -O3)
    endif()
endif()

# Include directories
include_directories(${CMAKE_SOURCE_DIR}/include)
include_directories(${Boost_INCLUDE_DIRS})

# Main executable
add_executable(${PROJECT_NAME}
    src/main.cpp
    src/demo.cpp
)