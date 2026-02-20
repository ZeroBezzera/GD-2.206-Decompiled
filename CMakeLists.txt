cmake_minimum_required(VERSION 3.15)
project(GD_Decompiled LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Include directories (headers + bundled cocos headers)
include_directories(
    ${CMAKE_SOURCE_DIR}/headers
    ${CMAKE_SOURCE_DIR}/cocos-headers/cocos-headers-master
)

# Collect sources
file(GLOB_RECURSE GD_SOURCES CONFIGURE_DEPENDS
    ${CMAKE_SOURCE_DIR}/src/*.cpp
)

if(NOT GD_SOURCES)
    message(WARNING "No source files found in ${CMAKE_SOURCE_DIR}/src")
endif()

add_executable(gd_decompiled ${GD_SOURCES})

target_compile_definitions(gd_decompiled PRIVATE _CRT_SECURE_NO_WARNINGS)
if(WIN32)
    target_compile_definitions(gd_decompiled PRIVATE WIN32)
endif()

# Set some safe defaults; additional link libraries should be added as needed
target_compile_options(gd_decompiled PRIVATE $<$<CXX_COMPILER_ID:MSVC>:/W3> $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra>)

message(STATUS "Configured GD_Decompiled with ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_STANDARD}")
