cmake_minimum_required(VERSION 3.20)
project(macros VERSION 1.0.0)

add_library(kani_macros INTERFACE)
add_library(kani::macros ALIAS kani_macros)

target_include_directories(kani_macros INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_compile_definitions(kani_macros INTERFACE
        KANI_INCLUDED_MACROS_HPP
)

###

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

install(TARGETS kani_macros EXPORT kani_macros_targets)
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

configure_package_config_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/kani_macrosConfig.cmake.in"
        "${CMAKE_CURRENT_BINARY_DIR}/kani_macrosConfig.cmake"
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kani_macros
)

write_basic_package_version_file(
        "${CMAKE_CURRENT_BINARY_DIR}/kani_macrosConfigVersion.cmake"
        COMPATIBILITY SameMajorVersion
)

install(EXPORT kani_macros_targets
        FILE kani_macros_targets.cmake
        NAMESPACE kani::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kani_macros
)

install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/kani_macrosConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/kani_macrosConfigVersion.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kani_macros
)