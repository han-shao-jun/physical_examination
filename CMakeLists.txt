# The following five lines of boilerplate have to be in your project's
# CMakeLists in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.16)

set(ENV{ESP_ROM_ELF_DIR} C:/Programs/Espressif/tools/esp-rom-elfs/20241011)
set(ENV{IDF_PATH} C:/Programs/Espressif/frameworks/esp-idf-v5.4.1)
set(IDF_TARGET esp32s3)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)

project(hello C)

