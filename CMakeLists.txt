cmake_minimum_required(VERSION 3.16)
project(achilles VERSION 3 LANGUAGES CXX)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Build type" FORCE)
endif()

include(GNUInstallDirs)

find_package(SDL2 REQUIRED CONFIG)
find_package(OpenGL REQUIRED)
if(NOT TARGET OpenGL::GLU)
  message(FATAL_ERROR "GLU not found (Debian/Ubuntu: libglu1-mesa-dev)")
endif()
find_package(PNG) # optional, for screenshots

add_executable(achilles
  angle.cc braininfo.cc color.cc energy.cc gene.cc hebbian.cc id.cc
  idserver.cc license.cc main.cc opengl.cc org.cc orglist.cc quicksort.cc
  screenshot.cc universe.cc vector.cc world.cc)

target_link_libraries(achilles PRIVATE SDL2::SDL2 OpenGL::GL OpenGL::GLU)

if(PNG_FOUND)
  target_compile_definitions(achilles PRIVATE HAVE_LIBPNG)
  target_link_libraries(achilles PRIVATE PNG::PNG)
else()
  message(STATUS "libpng not found: building without screenshot support")
endif()

install(TARGETS achilles RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
