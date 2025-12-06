cmake_minimum_required(VERSION 4.0)
project(Tarefa3e4)

set(CMAKE_CXX_STANDARD 20)

add_executable(Tarefa3e4
        vec3.h
        color.h
        ray.h
        main.cpp
        hittable.h
        sphere.h
        hittable_list.h
        rtweekend.h
        camera.h
        interval.h
)
