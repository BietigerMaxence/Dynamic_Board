cmake_minimum_required(VERSION 4.3)
project(Dynamic_Board C)

set(CMAKE_C_STANDARD 23)

include_directories(.)

add_executable(Dynamic_Board
        int_vector.c
        int_vector.h
        main.c)
