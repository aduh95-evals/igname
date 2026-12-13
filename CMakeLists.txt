cmake_minimum_required(VERSION 3.16)
project(igname VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

set(IGNAME_SIMDUTF_DIR "" CACHE PATH "Directory containing simdutf.h/simdutf.cpp")
set(IGNAME_FAST_FLOAT_DIR "" CACHE PATH "Directory containing fast_float/fast_float.h")
set(IGNAME_USE_SIMDUTF "AUTO" CACHE STRING "Use system simdutf via find_package (AUTO, ON, OFF)")
set_property(CACHE IGNAME_USE_SIMDUTF PROPERTY STRINGS AUTO ON OFF)
set(IGNAME_USE_FAST_FLOAT "AUTO" CACHE STRING "Use system fast_float via find_package (AUTO, ON, OFF)")
set_property(CACHE IGNAME_USE_FAST_FLOAT PROPERTY STRINGS AUTO ON OFF)
option(IGNAME_SANITIZE "Build tests with ASan and UBSan" OFF)

include(GNUInstallDirs)

string(COMPARE EQUAL "${CMAKE_SOURCE_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}" IGNAME_IS_TOP_LEVEL)
option(IGNAME_INSTALL "Generate install target" ${IGNAME_IS_TOP_LEVEL})

add_library(igname INTERFACE)
add_library(igname::igname ALIAS igname)
target_compile_features(igname INTERFACE cxx_std_20)
target_include_directories(igname INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

if(IGNAME_SIMDUTF_DIR)
  add_library(igname_simdutf STATIC ${IGNAME_SIMDUTF_DIR}/simdutf.cpp)
  target_include_directories(igname_simdutf PUBLIC ${IGNAME_SIMDUTF_DIR})
  target_link_libraries(igname INTERFACE $<BUILD_INTERFACE:igname_simdutf>)
  target_compile_definitions(igname INTERFACE $<BUILD_INTERFACE:IGNAME_USE_SIMDUTF>)
elseif(IGNAME_USE_SIMDUTF)
  string(TOUPPER "${IGNAME_USE_SIMDUTF}" _igname_use_simdutf)
  if(_igname_use_simdutf STREQUAL "AUTO")
    find_package(simdutf QUIET)
  else()
    find_package(simdutf REQUIRED)
  endif()
  if(simdutf_FOUND)
    target_link_libraries(igname INTERFACE $<BUILD_INTERFACE:simdutf::simdutf>)
    target_compile_definitions(igname INTERFACE $<BUILD_INTERFACE:IGNAME_USE_SIMDUTF>)
  endif()
endif()
if(IGNAME_FAST_FLOAT_DIR)
  target_include_directories(igname INTERFACE $<BUILD_INTERFACE:${IGNAME_FAST_FLOAT_DIR}>)
  target_compile_definitions(igname INTERFACE $<BUILD_INTERFACE:IGNAME_USE_FAST_FLOAT>)
elseif(IGNAME_USE_FAST_FLOAT)
  string(TOUPPER "${IGNAME_USE_FAST_FLOAT}" _igname_use_fast_float)
  if(_igname_use_fast_float STREQUAL "AUTO")
    find_package(FastFloat QUIET)
  else()
    find_package(FastFloat REQUIRED)
  endif()
  if(FastFloat_FOUND)
    target_link_libraries(igname INTERFACE $<BUILD_INTERFACE:FastFloat::fast_float>)
    target_compile_definitions(igname INTERFACE $<BUILD_INTERFACE:IGNAME_USE_FAST_FLOAT>)
  endif()
endif()

option(IGNAME_WERROR "Treat compiler warnings as errors" OFF)

# Node.js builds without exceptions or RTTI; so do we.
if(MSVC)
  # Replace the default /EHsc and /GR rather than overriding them.
  string(REGEX REPLACE "/EHsc|/GR" "" CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
  set(IGNAME_FLAGS /W4 /GR- /EHs-c- /permissive- /utf-8
      /D_HAS_EXCEPTIONS=0 /D_CRT_SECURE_NO_WARNINGS)
  if(IGNAME_WERROR)
    list(APPEND IGNAME_FLAGS /WX)
  endif()
else()
  set(IGNAME_FLAGS -Wall -Wextra -Wpedantic -fno-exceptions -fno-rtti)
  if(IGNAME_WERROR)
    list(APPEND IGNAME_FLAGS -Werror)
  endif()
endif()
if(IGNAME_SANITIZE)
  list(APPEND IGNAME_FLAGS -fsanitize=address,undefined -fno-sanitize-recover=all)
  set(IGNAME_LINK -fsanitize=address,undefined)
endif()

function(igname_executable name)
  add_executable(${name} ${ARGN})
  target_link_libraries(${name} PRIVATE igname ${IGNAME_LINK})
  target_compile_options(${name} PRIVATE ${IGNAME_FLAGS})
endfunction()

igname_executable(igname_suite test/suite.cc)
igname_executable(igname_unit test/unit.cc)
igname_executable(igname_emit test/emit.cc)
igname_executable(igname_bench bench/bench.cc)
igname_executable(igname_events tools/events.cc)
igname_executable(igname_json tools/json.cc)
igname_executable(igname_format tools/format.cc)
# The fuzzer harness builds with -fsanitize=fuzzer (clang only).
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_executable(igname_fuzz test/fuzz.cc)
  target_link_libraries(igname_fuzz PRIVATE igname)
  target_compile_options(igname_fuzz PRIVATE -fsanitize=fuzzer,address,undefined -fno-exceptions -fno-rtti)
  target_link_options(igname_fuzz PRIVATE -fsanitize=fuzzer,address,undefined)
  set_target_properties(igname_fuzz PROPERTIES EXCLUDE_FROM_ALL ON)
  add_executable(igname_fuzz_emit test/fuzz_emit.cc)
  target_link_libraries(igname_fuzz_emit PRIVATE igname)
  target_compile_options(igname_fuzz_emit PRIVATE -fsanitize=fuzzer,address,undefined -fno-exceptions -fno-rtti)
  target_link_options(igname_fuzz_emit PRIVATE -fsanitize=fuzzer,address,undefined)
  set_target_properties(igname_fuzz_emit PROPERTIES EXCLUDE_FROM_ALL ON)
endif()

enable_testing()
add_test(NAME suite COMMAND igname_suite ${CMAKE_SOURCE_DIR}/test/yaml-test-suite)
add_test(NAME unit COMMAND igname_unit)
add_test(NAME emit COMMAND igname_emit ${CMAKE_SOURCE_DIR}/test/yaml-test-suite)
find_package(Python3 COMPONENTS Interpreter)
if(Python3_FOUND)
  add_test(NAME json COMMAND ${Python3_EXECUTABLE} -I
           ${CMAKE_SOURCE_DIR}/test/check_json.py $<TARGET_FILE:igname_json>
           ${CMAKE_SOURCE_DIR}/test/yaml-test-suite)
endif()

if(IGNAME_INSTALL)
  include(CMakePackageConfigHelpers)

  install(TARGETS igname EXPORT ignameTargets)
  install(DIRECTORY include/igname DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")

  install(EXPORT ignameTargets
    NAMESPACE igname::
    DESTINATION "${CMAKE_INSTALL_DATADIR}/cmake/igname")

  configure_package_config_file(
    cmake/ignameConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_DATADIR}/cmake/igname")

  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion
    ARCH_INDEPENDENT)

  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_DATADIR}/cmake/igname")

  if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
    set(IGNAME_PKGCONFIG_INCLUDEDIR "${CMAKE_INSTALL_INCLUDEDIR}")
  else()
    set(IGNAME_PKGCONFIG_INCLUDEDIR "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
  endif()
  configure_file(
    cmake/igname.pc.in
    "${CMAKE_CURRENT_BINARY_DIR}/igname.pc"
    @ONLY)
  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/igname.pc"
    DESTINATION "${CMAKE_INSTALL_DATADIR}/pkgconfig")
endif()
