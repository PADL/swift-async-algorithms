cmake_minimum_required(VERSION 3.26)
project(AsyncAlgorithms LANGUAGES Swift)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# Resolve the Swift module triple (used in installed swiftmodule paths).
if(NOT Swift_MODULE_TRIPLE)
  execute_process(
    COMMAND ${CMAKE_Swift_COMPILER} -print-target-info
    OUTPUT_VARIABLE _swift_target_info_json)
  string(JSON Swift_MODULE_TRIPLE GET "${_swift_target_info_json}" "target" "moduleTriple")
  set(Swift_MODULE_TRIPLE "${Swift_MODULE_TRIPLE}"
    CACHE STRING "swift module triple used for installed swiftmodule/swiftinterface files")
endif()

if(CMAKE_SYSTEM_NAME STREQUAL Darwin)
  set(SWIFT_OS_DIR macosx)
else()
  string(TOLOWER "${CMAKE_SYSTEM_NAME}" SWIFT_OS_DIR)
endif()

set(CMAKE_Swift_MODULE_DIRECTORY "${CMAKE_BINARY_DIR}/swift")

find_package(SwiftCollections REQUIRED)

# Availability macros from Package.swift. These define the `AsyncAlgorithms
# 1.x` availability spellings used in the sources. Each must be wrapped in its
# own SHELL: prefix so CMake doesn't deduplicate the repeated
# -enable-experimental-feature flag.
set(_availability_macros
  "AvailabilityMacro=AsyncAlgorithms 1.0:macOS 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0"
  "AvailabilityMacro=AsyncAlgorithms 1.1:macOS 15.0, iOS 18.0, tvOS 18.0, watchOS 11.0, visionOS 2.0"
  "AvailabilityMacro=AsyncAlgorithms 1.2:macOS 15.0, iOS 18.0, tvOS 18.0, watchOS 11.0, visionOS 2.0"
  "AvailabilityMacro=AsyncAlgorithms 1.3:macOS 15.0, iOS 18.0, tvOS 18.0, watchOS 11.0, visionOS 2.0"
  "StrictConcurrency=complete")

file(GLOB_RECURSE ASYNC_ALGORITHMS_SOURCES CONFIGURE_DEPENDS
  Sources/AsyncAlgorithms/*.swift)

add_library(AsyncAlgorithms SHARED ${ASYNC_ALGORITHMS_SOURCES})
target_link_libraries(AsyncAlgorithms
  PUBLIC
    SwiftCollections::DequeModule
    SwiftCollections::OrderedCollections)
foreach(_macro IN LISTS _availability_macros)
  target_compile_options(AsyncAlgorithms PRIVATE
    "$<$<COMPILE_LANGUAGE:Swift>:SHELL:-enable-experimental-feature \"${_macro}\">")
endforeach()
set_target_properties(AsyncAlgorithms PROPERTIES
  SOVERSION 0
  INTERFACE_INCLUDE_DIRECTORIES
    "$<BUILD_INTERFACE:${CMAKE_Swift_MODULE_DIRECTORY}>;$<INSTALL_INTERFACE:${CMAKE_INSTALL_LIBDIR}/swift/${SWIFT_OS_DIR}>")

install(TARGETS AsyncAlgorithms
  EXPORT AsyncAlgorithmsTargets
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

install(FILES "${CMAKE_Swift_MODULE_DIRECTORY}/AsyncAlgorithms.swiftmodule"
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/swift/${SWIFT_OS_DIR}/AsyncAlgorithms.swiftmodule
  RENAME ${Swift_MODULE_TRIPLE}.swiftmodule)
install(FILES "${CMAKE_Swift_MODULE_DIRECTORY}/AsyncAlgorithms.swiftdoc"
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/swift/${SWIFT_OS_DIR}/AsyncAlgorithms.swiftmodule
  RENAME ${Swift_MODULE_TRIPLE}.swiftdoc)

install(EXPORT AsyncAlgorithmsTargets
  FILE AsyncAlgorithmsTargets.cmake
  NAMESPACE AsyncAlgorithms::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AsyncAlgorithms)

configure_package_config_file(
  cmake/AsyncAlgorithmsConfig.cmake.in
  "${CMAKE_CURRENT_BINARY_DIR}/AsyncAlgorithmsConfig.cmake"
  INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AsyncAlgorithms)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/AsyncAlgorithmsConfig.cmake"
  cmake/FindSwiftCollections.cmake
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AsyncAlgorithms)
