cmake_minimum_required(VERSION 3.10)
project(Lighting)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Add include directory
include_directories(${PROJECT_SOURCE_DIR}/include)

# Gather all source files in src
file(GLOB SOURCES ${PROJECT_SOURCE_DIR}/src/*.cpp)
file(GLOB SRC_HEADERS "${PROJECT_SOURCE_DIR}/include/*.h")

# GLAD source
set (GLAD_SRC "${PROJECT_SOURCE_DIR}/include/glad.c")

# Add executable
add_executable(${PROJECT_NAME} ${SOURCES} ${GLAD_SRC})

#Dependencies
# GLFW
find_package(glfw3 REQUIRED)  # Requires GLFW installed on your system

# GLM
find_package(glm REQUIRED)

# Link libraries
target_link_libraries(${PROJECT_NAME} PRIVATE glfw glm::glm)

