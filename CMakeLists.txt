cmake_minimum_required(VERSION 3.20)

add_library(hip_dummy INTERFACE
)
add_library(hip_device INTERFACE)
add_library(hip_host INTERFACE)
add_library(hip::device ALIAS hip_device)
add_library(hip::host ALIAS hip_host)

target_compile_definitions(hip_device INTERFACE __device__=)
target_compile_definitions(hip_device INTERFACE __host__=)
target_link_libraries(hip_dummy INTERFACE
    hip::device
    hip::host
)
