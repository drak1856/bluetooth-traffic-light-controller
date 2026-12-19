# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.3.1)
set(toolchainVersion 15_2_Rel1)
set(picotoolVersion 2.3.1)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico2_w CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(blue_commander C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(blue_commander bluetooth_commander.cpp )
target_sources(blue_commander PRIVATE
    microblue.cpp microblue_protocol.cpp)

target_compile_definitions(blue_commander PRIVATE
    COMMANDER_DIAGNOSTICS=1
    CYW43_LWIP=0
    PICO_STDIO_USB_STDOUT_TIMEOUT_US=0
    PICO_STDIO_DEADLOCK_TIMEOUT_MS=0)

pico_set_program_name(blue_commander "blue_commander")
pico_set_program_version(blue_commander "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(blue_commander 0)
pico_enable_stdio_usb(blue_commander 1)

# Add the standard library to the build
target_link_libraries(blue_commander PRIVATE
    pico_stdlib hardware_adc hardware_pwm
    pico_btstack_ble pico_btstack_cyw43
    pico_cyw43_arch_poll)
    pico_btstack_make_gatt_header(
    blue_commander PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}/microblue_profile.gatt")
# Add the standard include files to the build
target_include_directories(blue_commander PRIVATE
        ${CMAKE_CURRENT_LIST_DIR}
)

# Add any user requested libraries
target_link_libraries(blue_commander 
        
        )

pico_add_extra_outputs(blue_commander)

