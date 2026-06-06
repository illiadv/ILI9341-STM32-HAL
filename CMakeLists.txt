cmake_minimum_required(VERSION 3.22)
project(ili9341-stm32-hal-lib)

add_library(ili9341-stm32-hal STATIC
    src/ili9341.c
    src/ili9341_gfx.c
    src/ili9341_font.c
)

target_include_directories(ili9341-stm32-hal
    PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_link_libraries(ili9341-stm32-hal PUBLIC ili9341-interface)
