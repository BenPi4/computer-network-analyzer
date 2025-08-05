cmake_minimum_required(VERSION 3.10)
project(NetworkProject C)

set(CMAKE_C_STANDARD 99)

add_executable(NetworkProject
        main.c
        network.c
        prim.c
        paths.c
        routing.c
        free.c
)

