cmake_minimum_required(VERSION 3.20) # Using 3.20 is safer than 4.0
project(snake)

set(CMAKE_CXX_STANDARD 17) # Using 17 is also very common and safe

# 1. SET THE PATH FIRST
# Make sure this path is 100% correct on your computer!
set(SFML_DIR "C:/SFML/SFML-2.6.2/lib/cmake/SFML")

# 2. FIND THE PACKAGE SECOND (only need to do this once)
find_package(SFML 2.6.2 COMPONENTS graphics window system REQUIRED)

# 3. ADD YOUR EXECUTABLE
add_executable(snake main.cpp)

# 4. LINK THE LIBRARIES
target_link_libraries(snake PRIVATE sfml-graphics sfml-window sfml-system)