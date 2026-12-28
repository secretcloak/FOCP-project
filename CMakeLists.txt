cmake_minimum_required(VERSION 3.16)
project(space_shooter CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SFML 2.5 COMPONENTS graphics window system audio REQUIRED)

add_executable(space_shooter Main.cpp)
target_link_libraries(space_shooter PRIVATE sfml-graphics sfml-window sfml-system sfml-audio)
