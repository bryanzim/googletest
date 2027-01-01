# Note: CMake support is community-based. The maintainers do not use CMake
# internally.

cmake_minimum_required(VERSION 3.16)

project(googletest-distribution LANGUAGES C CXX)
set(GOOGLETEST_VERSION 1.18.0)

if(NOT CYGWIN AND NOT MSYS AND NOT ${CMAKE_SYSTEM_NAME} STREQUAL QNX)
  set(CMAKE_C_EXTENSIONS OFF)
  set(CMAKE_CXX_EXTENSIONS OFF)
endif()

# Compile this project with the newest C and C++ modes the toolchain supports.
# /std:c++latest and /std:clatest are the newest modes MSVC and clang-cl share.
# Named /std:c++23 is not the latest mode on clang-cl, and MSVC maps C++26 to
# /std:c++latest. CMAKE_CXX_STANDARD 23 keeps CMake from adding /std:c++17 for
# the cxx_std_17 compile feature.
if(MSVC)
  set(CMAKE_C_STANDARD 23)
  set(CMAKE_C_STANDARD_REQUIRED OFF)
  set(CMAKE_CXX_STANDARD 23)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  add_compile_options(
    "$<$<COMPILE_LANGUAGE:C>:/std:clatest>"
    "$<$<COMPILE_LANGUAGE:CXX>:/std:c++latest>"
    "$<$<COMPILE_LANGUAGE:CXX>:/Zc:__cplusplus>")
  message(STATUS "Google Test C standard: /std:clatest")
  message(STATUS "Google Test C++ standard: /std:c++latest")
else()
  if(NOT DEFINED CMAKE_C_STANDARD)
    set(CMAKE_C_STANDARD 23)
    set(CMAKE_C_STANDARD_REQUIRED OFF)
  endif()
  if(NOT DEFINED CMAKE_CXX_STANDARD)
    if(CMAKE_VERSION VERSION_GREATER_EQUAL "3.25")
      set(CMAKE_CXX_STANDARD 26)
    else()
      set(CMAKE_CXX_STANDARD 23)
    endif()
    set(CMAKE_CXX_STANDARD_REQUIRED OFF)
  endif()
  message(STATUS "Google Test C standard: ${CMAKE_C_STANDARD}")
  message(STATUS "Google Test C++ standard: ${CMAKE_CXX_STANDARD}")
endif()
set(GOOGLETEST_LATEST_STANDARDS_APPLIED TRUE)

enable_testing()

include(CMakeDependentOption)
include(GNUInstallDirs)

# Note that googlemock target already builds googletest.
option(BUILD_GMOCK "Builds the googlemock subproject" ON)
option(INSTALL_GTEST "Enable installation of googletest. (Projects embedding googletest may want to turn this OFF.)" ON)
option(GTEST_HAS_ABSL "Use Abseil and RE2. Requires Abseil and RE2 to be separately added to the build." OFF)

if(GTEST_HAS_ABSL)
  if(NOT TARGET absl::base)
    find_package(absl REQUIRED)
  endif()
  if(NOT TARGET re2::re2)
    find_package(re2 REQUIRED)
  endif()
endif()

if(BUILD_GMOCK)
  add_subdirectory( googlemock )
else()
  add_subdirectory( googletest )
endif()
