cmake_minimum_required(VERSION 3.16)
project(igname VERSION 0.1.0 LANGUAGES CXX) # x-release-please-version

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

add_library(igname src/igname.cc)
add_library(igname::igname ALIAS igname)
set_target_properties(igname PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_features(igname PUBLIC cxx_std_20)
target_compile_definitions(igname
  PUBLIC IGNAME_COMPILED
  PRIVATE IGNAME_IMPLEMENTATION)
if(BUILD_SHARED_LIBS)
  target_compile_definitions(igname PUBLIC IGNAME_SHARED)
  set_target_properties(igname PROPERTIES
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON)
endif()
target_include_directories(igname PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

set(_igname_uses_system_simdutf OFF)
if(IGNAME_SIMDUTF_DIR)
  add_library(igname_simdutf OBJECT ${IGNAME_SIMDUTF_DIR}/simdutf.cpp)
  set_target_properties(igname_simdutf PROPERTIES POSITION_INDEPENDENT_CODE ON)
  target_include_directories(igname_simdutf PUBLIC ${IGNAME_SIMDUTF_DIR})
  target_include_directories(igname PRIVATE ${IGNAME_SIMDUTF_DIR})
  target_sources(igname PRIVATE $<TARGET_OBJECTS:igname_simdutf>)
  target_compile_definitions(igname PRIVATE IGNAME_USE_SIMDUTF)
elseif(IGNAME_USE_SIMDUTF)
  string(TOUPPER "${IGNAME_USE_SIMDUTF}" _igname_use_simdutf)
  if(_igname_use_simdutf STREQUAL "AUTO")
    find_package(simdutf QUIET)
  else()
    find_package(simdutf REQUIRED)
  endif()
  if(simdutf_FOUND)
    set(_igname_uses_system_simdutf ON)
    target_link_libraries(igname PRIVATE simdutf::simdutf)
    target_compile_definitions(igname PRIVATE IGNAME_USE_SIMDUTF)
  endif()
endif()
if(IGNAME_FAST_FLOAT_DIR)
  target_include_directories(igname PRIVATE ${IGNAME_FAST_FLOAT_DIR})
  target_compile_definitions(igname PRIVATE IGNAME_USE_FAST_FLOAT)
elseif(IGNAME_USE_FAST_FLOAT)
  string(TOUPPER "${IGNAME_USE_FAST_FLOAT}" _igname_use_fast_float)
  if(_igname_use_fast_float STREQUAL "AUTO")
    find_package(FastFloat QUIET)
  else()
    find_package(FastFloat REQUIRED)
  endif()
  if(FastFloat_FOUND)
    target_link_libraries(igname PRIVATE $<BUILD_INTERFACE:FastFloat::fast_float>)
    target_compile_definitions(igname PRIVATE IGNAME_USE_FAST_FLOAT)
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

target_compile_options(igname PRIVATE ${IGNAME_FLAGS})
if(IGNAME_LINK)
  target_link_options(igname PRIVATE ${IGNAME_LINK})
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

set(IGNAME_YAML_TEST_SUITE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/test/yaml-test-suite"
    CACHE PATH "Directory containing the YAML test suite data")
if(IGNAME_YAML_TEST_SUITE_DIR)
  get_filename_component(_igname_yaml_test_suite_dir "${IGNAME_YAML_TEST_SUITE_DIR}" ABSOLUTE)
else()
  set(_igname_yaml_test_suite_dir "")
endif()

enable_testing()
add_test(NAME unit COMMAND igname_unit)
if(_igname_yaml_test_suite_dir AND IS_DIRECTORY "${_igname_yaml_test_suite_dir}")
  add_test(NAME suite COMMAND igname_suite "${_igname_yaml_test_suite_dir}")
  add_test(NAME emit COMMAND igname_emit "${_igname_yaml_test_suite_dir}")
  find_package(Python3 COMPONENTS Interpreter)
  if(Python3_FOUND)
    add_test(NAME json COMMAND ${Python3_EXECUTABLE} -I
             ${CMAKE_CURRENT_SOURCE_DIR}/test/check_json.py $<TARGET_FILE:igname_json>
             "${_igname_yaml_test_suite_dir}")
  endif()
else()
  message(STATUS "YAML test suite not found at ${_igname_yaml_test_suite_dir}; skipping suite, emit, and json tests")
endif()

if(IGNAME_INSTALL)
  include(CMakePackageConfigHelpers)

  install(TARGETS igname EXPORT ignameTargets
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
  install(DIRECTORY include/igname DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")

  install(EXPORT ignameTargets
    NAMESPACE igname::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/igname")

  set(IGNAME_CONFIG_DEPS "")
  set(IGNAME_PKGCONFIG_REQUIRES_PRIVATE "")
  if(_igname_uses_system_simdutf AND NOT BUILD_SHARED_LIBS)
    set(IGNAME_CONFIG_DEPS "include(CMakeFindDependencyMacro)\nfind_dependency(simdutf)\n")
    set(IGNAME_PKGCONFIG_REQUIRES_PRIVATE "\nRequires.private: simdutf")
  endif()

  configure_package_config_file(
    cmake/ignameConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/igname")

  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion)

  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/ignameConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/igname")

  if(IS_ABSOLUTE "${CMAKE_INSTALL_LIBDIR}")
    set(IGNAME_PKGCONFIG_LIBDIR "${CMAKE_INSTALL_LIBDIR}")
  else()
    set(IGNAME_PKGCONFIG_LIBDIR "\${prefix}/${CMAKE_INSTALL_LIBDIR}")
  endif()
  if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
    set(IGNAME_PKGCONFIG_INCLUDEDIR "${CMAKE_INSTALL_INCLUDEDIR}")
  else()
    set(IGNAME_PKGCONFIG_INCLUDEDIR "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
  endif()
  if(BUILD_SHARED_LIBS)
    set(IGNAME_PKGCONFIG_CFLAGS " -DIGNAME_SHARED")
  else()
    set(IGNAME_PKGCONFIG_CFLAGS "")
  endif()
  configure_file(
    cmake/igname.pc.in
    "${CMAKE_CURRENT_BINARY_DIR}/igname.pc"
    @ONLY)
  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/igname.pc"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
endif()
