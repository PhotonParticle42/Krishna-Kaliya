# 1. Minimum CMake version required
cmake_minimum_required(VERSION 3.10)

# 2. Project name and language (CXX for C++)
project(Krishna-Kaliya LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 3. Add the executable target
find_package(SFML 2.5 COMPONENTS graphics window system REQUIRED)
add_executable(binary src/main.cpp)
target_link_libraries(binary sfml-graphics sfml-window sfml-system)
