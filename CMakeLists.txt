cmake_minimum_required(VERSION 3.16)
project(mechanicsdsl_pendulum_rpi VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Release build with Raspberry Pi ARM optimisations by default
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

# Optimisation flags. 64-bit ARM always has NEON and rejects -mfpu; a cross
# compiler rejects -march=native.
set(MDSL_FLAGS "-O3 -ffast-math")
if(NOT CMAKE_CROSSCOMPILING)
  set(MDSL_FLAGS "${MDSL_FLAGS} -march=native")
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^armv7")
  set(MDSL_FLAGS "${MDSL_FLAGS} -march=armv7-a")
endif()
if(CMAKE_SYSTEM_PROCESSOR MATCHES "^armv[78]")
  set(MDSL_FLAGS "${MDSL_FLAGS} -mfpu=neon-vfpv4")
endif()
set(CMAKE_CXX_FLAGS_RELEASE "${MDSL_FLAGS}")

# ---------------------------------------------------------------------------
# pigpio dependency
# ---------------------------------------------------------------------------
# Set PIGPIO_ROOT to a pigpio build directory when cross-compiling.
set(PIGPIO_ROOT "" CACHE PATH "pigpio build directory")
find_library(PIGPIO_LIB NAMES pigpio
  HINTS ${PIGPIO_ROOT} /usr/lib /usr/local/lib)
find_path(PIGPIO_INCLUDE NAMES pigpio.h
  HINTS ${PIGPIO_ROOT} /usr/include /usr/local/include)

if(NOT PIGPIO_LIB OR NOT PIGPIO_INCLUDE)
  message(FATAL_ERROR
    "pigpio not found. Install with: sudo apt-get install pigpio libpigpio-dev")
endif()

# ---------------------------------------------------------------------------
# Examples
# ---------------------------------------------------------------------------
add_executable(pendulum_rpi
  examples/raspberrypi_pendulum/pendulum_rpi.cpp)
add_executable(double_pendulum_rpi
  examples/raspberry_pi_double_pendulum/double_pendulum_rpi.cpp)

foreach(target pendulum_rpi double_pendulum_rpi)
  target_include_directories(${target} PRIVATE ${PIGPIO_INCLUDE})
  target_link_libraries(${target} PRIVATE ${PIGPIO_LIB} pthread m)
  target_compile_options(${target} PRIVATE -Wall -Wextra -Wpedantic)
endforeach()

# ---------------------------------------------------------------------------
# Install
# ---------------------------------------------------------------------------
install(TARGETS pendulum_rpi double_pendulum_rpi DESTINATION bin)

message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "Compiler: ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION}")
message(STATUS "pigpio: ${PIGPIO_LIB}")

# ---------------------------------------------------------------------------
# Usage hint
# ---------------------------------------------------------------------------
add_custom_target(run_pendulum
  COMMAND sudo ./pendulum_rpi
  DEPENDS pendulum_rpi
  COMMENT "Running pendulum simulation (requires root for pigpio + RT scheduling)"
)
