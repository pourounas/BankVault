cmake_minimum_required(VERSION 3.20)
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

# Boost library configuration - use static libraries
set(Boost_USE_STATIC_LIBS ON)
set(Boost_USE_MULTITHREADED ON)
set(Boost_USE_STATIC_RUNTIME OFF)

# Find Boost with required components
find_package(Boost REQUIRED COMPONENTS
        system
        filesystem
        thread
        unit_test_framework
        regex
        random
        exception
        date_time
        timer
)

# Include directories
include_directories(${CMAKE_SOURCE_DIR}/include)
include_directories(${Boost_INCLUDE_DIRS})

# Main executable
add_executable(${PROJECT_NAME}
    src/main.cpp
    src/demo.cpp
)

# Link static Boost libraries
target_link_libraries(${PROJECT_NAME}
    PRIVATE
        Boost::system
        Boost::filesystem
        Boost::thread
        Boost::regex
        Boost::random
        Boost::exception
        Boost::date_time
        Boost::timer
)

# Set executable output directory
set_target_properties(${PROJECT_NAME} PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
)

# Enable testing
enable_testing()

# Testing support with Boost.Test (static)
file(GLOB TEST_SOURCES "tests/*.cpp")

if(TEST_SOURCES)
    add_executable(${PROJECT_NAME}_tests
        ${TEST_SOURCES}
    )

    target_link_libraries(${PROJECT_NAME}_tests
        PRIVATE
            Boost::unit_test_framework
            Boost::system
            Boost::filesystem
            Boost::thread
            Boost::regex
            Boost::random
            Boost::exception
            Boost::date_time
            Boost::timer
    )

    set_target_properties(${PROJECT_NAME}_tests PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
    )

    # Register Boost tests
    add_test(
        NAME BankVault_Tests
        COMMAND ${PROJECT_NAME}_tests
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
    )

    message(STATUS "Boost.Test framework enabled")
else()
    message(STATUS "No test files found in tests/ directory")
endif()

# Print configuration summary
message(STATUS "BankVault Configuration Summary")
message(STATUS "================================")
message(STATUS "Build Type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ Standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "C++ Compiler: ${CMAKE_CXX_COMPILER}")
message(STATUS "Static Libraries: ON")
message(STATUS "Boost Version: ${Boost_VERSION}")
message(STATUS "Boost Include Dir: ${Boost_INCLUDE_DIRS}")
message(STATUS "Boost Libraries: ${Boost_LIBRARIES}")
message(STATUS "Output Directory: ${CMAKE_BINARY_DIR}/bin")
message(STATUS "Testing: Boost.Test enabled")