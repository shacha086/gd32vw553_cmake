cmake_minimum_required(VERSION 3.16)
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR riscv)

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
set(CMAKE_EXECUTABLE_SUFFIX .elf)
project(gd32vw553 C ASM)

set(TOOLCHAIN_PREFIX "riscv-none-elf-")
set(CMAKE_C_COMPILER ${TOOLCHAIN_PREFIX}gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PREFIX}g++)
set(CMAKE_ASM_COMPILER ${TOOLCHAIN_PREFIX}gcc)
set(CMAKE_OBJCOPY ${TOOLCHAIN_PREFIX}objcopy CACHE INTERNAL "objcopy tool")
set(CMAKE_OBJDUMP ${TOOLCHAIN_PREFIX}objdump CACHE INTERNAL "objdump tool")
set(CMAKE_SIZE ${TOOLCHAIN_PREFIX}size CACHE INTERNAL "size tool")
set(CMAKE_AR ${TOOLCHAIN_PREFIX}ar)

set(COM_PORT 5)
set(ARCH_FLAGS "-march=rv32imac_zicsr -mabi=ilp32 -mcmodel=medlow -msmall-data-limit=8 -mdiv")
set(CMAKE_C_FLAGS "${ARCH_FLAGS} -fmessage-length=0 -fsigned-char -ffunction-sections -fdata-sections -std=gnu11")
set(CMAKE_ASM_FLAGS "${ARCH_FLAGS} -x assembler-with-cpp")

set(LDSCRIPT "${CMAKE_SOURCE_DIR}/Firmware/RISCV/env_Eclipse/GD32VW553xM.lds")
set(CMAKE_EXE_LINKER_FLAGS
        "${ARCH_FLAGS} -T${LDSCRIPT} -Wl,--cref -Wl,--gc-sections \
    --specs=nosys.specs --specs=nano.specs -nostartfiles -Wl,-Bstatic"
)

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -g -gdwarf-2 -O0")
else()
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2")
endif()

add_definitions(
        -DUSE_STDPERIPH_DRIVER
        -DHXTAL_VALUE=40000000U
)

include_directories(
        ${CMAKE_SOURCE_DIR}
        ${CMAKE_SOURCE_DIR}/src
        ${CMAKE_SOURCE_DIR}/Template
        ${CMAKE_SOURCE_DIR}/Utilities
        ${CMAKE_SOURCE_DIR}/Firmware/GD32VW55x_standard_peripheral/Include
        ${CMAKE_SOURCE_DIR}/Firmware/GD32VW55x_standard_peripheral
        ${CMAKE_SOURCE_DIR}/Firmware/RISCV/drivers
)

set(FIRMWARE_DIR ${CMAKE_SOURCE_DIR}/Firmware)

file(GLOB_RECURSE C_SOURCES
        "${FIRMWARE_DIR}/GD32VW55x_standard_peripheral/Source/*.c"
        "${FIRMWARE_DIR}/GD32VW55x_standard_peripheral/*.c"
        "${FIRMWARE_DIR}/RISCV/env_Eclipse/*.c"
        "${FIRMWARE_DIR}/RISCV/stubs/*.c"
        "${FIRMWARE_DIR}/RISCV/drivers/*.c"
        "${CMAKE_SOURCE_DIR}/Template/*.c"
        "${CMAKE_SOURCE_DIR}/Utilities/*.c"
        "${CMAKE_SOURCE_DIR}/src/*.c"
)

set(ASM_SOURCES
        ${FIRMWARE_DIR}/RISCV/env_Eclipse/start.S
        ${FIRMWARE_DIR}/RISCV/env_Eclipse/entry.S
)

add_executable(${PROJECT_NAME} ${C_SOURCES} ${ASM_SOURCES})

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
        COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:${PROJECT_NAME}> ${PROJECT_NAME}.hex
        COMMAND ${CMAKE_OBJCOPY} -O binary -S $<TARGET_FILE:${PROJECT_NAME}> ${PROJECT_NAME}.bin
        COMMAND ${CMAKE_OBJDUMP} -xS $<TARGET_FILE:${PROJECT_NAME}> > ${PROJECT_NAME}.s
        COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${PROJECT_NAME}>
        COMMENT "Post-build: generating hex, bin and disassembly"
)

find_program(GD32_TOOL_PATH GD32_ISP_CLI.exe)
get_filename_component(GD32_TOOL_DIR ${GD32_TOOL_PATH} DIRECTORY)
add_custom_target(flash
        COMMAND GD32_ISP_CLI.exe -c --pn ${COM_PORT} --br 512000 -i GD32VW553HMQ6 -d --a 08000000 --fn ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.bin --n
        WORKING_DIRECTORY ${GD32_TOOL_DIR}
        DEPENDS ${PROJECT_NAME}
        COMMENT "Flashing via UART..."
)