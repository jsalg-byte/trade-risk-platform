cmake_minimum_required(VERSION 3.25)
project(quant_engine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(quant_engine src/main.cpp)
target_include_directories(quant_engine PRIVATE include)
