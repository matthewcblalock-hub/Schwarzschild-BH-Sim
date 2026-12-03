cmake_minimum_required(VERSION 3.20)
project(bh-sim CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Default to an optimized build. A Debug build of this ray tracer is very slow.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

add_executable(bh-sim Main.cpp Render.cpp)

find_package(Threads REQUIRED)
target_link_libraries(bh-sim PRIVATE Threads::Threads)

if(APPLE)
  # macOS (arm64): use the GLFW static library bundled in the repo,
  # same as the Makefile.
  target_include_directories(bh-sim PRIVATE include)
  target_compile_definitions(bh-sim PRIVATE GL_SILENCE_DEPRECATION)
  target_compile_options(bh-sim PRIVATE -O3 -ffast-math -Wall)
  target_link_libraries(bh-sim PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include/lib-arm64/libglfw3.a
    "-framework OpenGL" "-framework Cocoa" "-framework IOKit" "-framework CoreFoundation")
else()
  # Windows (and Linux): GLFW comes from vcpkg (see vcpkg.json).
  # Do NOT add include/ here: it holds the Mac copy of glfw3.h.
  find_package(glfw3 CONFIG REQUIRED)
  find_package(OpenGL REQUIRED)
  target_link_libraries(bh-sim PRIVATE glfw OpenGL::GL)

  if(MSVC)
    # M_PI, and the equivalent of -ffast-math.
    target_compile_definitions(bh-sim PRIVATE _USE_MATH_DEFINES NOMINMAX)
    target_compile_options(bh-sim PRIVATE /fp:fast /W3)
  endif()
endif()
