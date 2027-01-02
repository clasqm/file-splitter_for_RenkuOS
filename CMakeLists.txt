cmake_minimum_required(VERSION 3.16)
project(FileSplitter LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(FileSplitter
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)

if(WIN32)
    target_sources(FileSplitter PRIVATE resources.rc)
endif()

target_link_libraries(FileSplitter PRIVATE Qt5::Widgets)
