cmake_minimum_required(VERSION 3.15)
project(gd-mod-engine LANGUAGES CXX)

find_package(Geode REQUIRED)

add_geode_mod(gd-mod-engine
    SOURCES src/main.cpp
)

target_link_libraries(gd-mod-engine PRIVATE Geode::geode)
