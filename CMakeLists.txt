cmake_minimum_required(VERSION 3.12)
project(Application)

find_package(Boost REQUIRED)

add_executable(myserver server.cpp)
target_include_directories(myserver PRIVATE &{Boost_INCLUDE_DIRS})

