cmake_minimum_required(VERSION 3.24)
project(uisurface VERSION 0.1.0 LANGUAGES C)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

option(UISURFACE_MACOS "Build the libcocoa display attachment" OFF)
option(UISURFACE_BUILD_DEMO "Build the macOS demonstration" OFF)
option(UISURFACE_BUILD_TESTS "Build the C tests" ${PROJECT_IS_TOP_LEVEL})

add_library(uisurface STATIC src/surface.c)
add_library(uisurface::uisurface ALIAS uisurface)
target_compile_features(uisurface PUBLIC c_std_17)
set_target_properties(uisurface PROPERTIES C_EXTENSIONS OFF)
target_include_directories(uisurface PUBLIC
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")
if(UNIX AND NOT APPLE)
    target_link_libraries(uisurface PRIVATE m)
endif()

if(UISURFACE_MACOS)
    if(NOT CMAKE_SYSTEM_NAME STREQUAL "Darwin")
        message(FATAL_ERROR "UISURFACE_MACOS requires macOS")
    endif()
    if(NOT TARGET libcocoa::libcocoa)
        find_package(libcocoa CONFIG REQUIRED)
    endif()
    target_sources(uisurface PRIVATE src/macos.c)
    target_link_libraries(uisurface PRIVATE libcocoa::libcocoa)
    install(FILES include/uisurface/macos.h DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/uisurface")
endif()

if(UISURFACE_BUILD_DEMO)
    if(NOT UISURFACE_MACOS)
        message(FATAL_ERROR "UISURFACE_BUILD_DEMO requires UISURFACE_MACOS")
    endif()
    add_executable(uisurface_demo MACOSX_BUNDLE demo/main.c)
    target_link_libraries(uisurface_demo PRIVATE uisurface libcocoa::libcocoa)
    set_target_properties(uisurface_demo PROPERTIES MACOSX_BUNDLE_GUI_IDENTIFIER org.libuisurface.demo)
endif()

if(UISURFACE_BUILD_TESTS)
    enable_testing()
    add_executable(uisurface_test tests/test_surface.c)
    target_link_libraries(uisurface_test PRIVATE uisurface)
    add_test(NAME surface.memory COMMAND uisurface_test)
    if(UISURFACE_MACOS)
        add_executable(uisurface_macos_test tests/test_macos.c)
        target_link_libraries(uisurface_macos_test PRIVATE uisurface libcocoa::libcocoa)
        add_test(NAME surface.macos COMMAND uisurface_macos_test)
    endif()
endif()

set(package "${CMAKE_INSTALL_LIBDIR}/cmake/uisurface")
configure_package_config_file(cmake/uisurfaceConfig.cmake.in "${CMAKE_CURRENT_BINARY_DIR}/uisurfaceConfig.cmake"
    INSTALL_DESTINATION "${package}")
write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/uisurfaceConfigVersion.cmake"
    COMPATIBILITY SameMinorVersion)
install(TARGETS uisurface EXPORT uisurfaceTargets ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}")
install(FILES include/uisurface/uisurface.h DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/uisurface")
install(EXPORT uisurfaceTargets NAMESPACE uisurface:: DESTINATION "${package}")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/uisurfaceConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/uisurfaceConfigVersion.cmake" DESTINATION "${package}")
