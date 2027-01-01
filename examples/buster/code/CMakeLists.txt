# iocom/examples/buster/code/CmakeLists.txt, 14.3.2026/pekka
#
# ESP-IDF build only: The second CMakeLists.txt in project source directory "code" 
# controls the the build process of the main component. 
# This component CMakeLists.txt file lists source files and registers the component
# to the ESP32 build system using idf_component_register.
#
cmake_minimum_required(VERSION 3.22)

# Project name.
set(E_PROJECT "buster")

# Select hardware setup to use (IO pins, etc)
set(E_HW "esphw")

# Set root folder E_ROOT for the build OS (/coderoot or c:/coderoot).
include("${COMPONENT_PATH}/../../../../eosal/osbuild/cmakedefs/eosal-root-path.txt")

# Include build variable settings common to ESP32 projects.
include("$ENV{E_ROOT}/eosal/osbuild/cmakedefs/eosal-defs-espidf.txt")

# List source files for the project. We do not need header files for now.
file(GLOB srcs "${COMPONENT_PATH}/*.c" "${COMPONENT_PATH}/*.cpp")

# This project depends on: 
set(requires ${E_REQUIRES})
list(APPEND requires "iodevice")

# if(IDF_TARGET STREQUAL "esp32p4" OR IDF_TARGET STREQUAL "esp32s3")
#     list(APPEND requires esp_video)
# else()
    # list(APPEND requires esp32-camera)
# endif()

# Set include path for the project and for IO pin and communication signal configuration (for this hardware).
set(includes ${E_INCLUDE_DIRS})
# list(APPEND includes "$ENV{E_ROOT}/iocom/examples/${E_PROJECT}")
#list(APPEND includes "$ENV{E_ROOT}/iocom/examples/${E_PROJECT}/config/include/${E_HW}")

# set(priv_includes "${COMPONENT_DIR}")
# list(APPEND priv_includes "${COMPONENT_DIR}/config/include/${E_HW}")
set(priv_includes "$ENV{E_ROOT}/iocom/examples/${E_PROJECT}")
list(APPEND priv_includes "$ENV{E_ROOT}/iocom/examples/${E_PROJECT}/config/include/${E_HW}")

set(EXTRA_COMPONENT_DIRS ${E_EXTRA_COMPONENT_DIRS})
# list(APPEND EXTRA_COMPONENT_DIRS "$ENV{E_ROOT}/iocom/examples/${E_PROJECT}/code")

# Register eosal as ESP-IDF component.
idf_component_register(SRCS "${srcs}" INCLUDE_DIRS "${includes}" PRIV_INCLUDE_DIRS "${priv_includes}" REQUIRES "${requires}" )

# Example: disable -Wunused-variable for this component
target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-missing-field-initializers)


