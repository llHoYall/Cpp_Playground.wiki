```cmake
cmake_minimum_required(VERSION 3.8)

set(CMAKE_CXX_STANDARD 17)

project(example)

file (GLOB SRCS
  src/main.cpp
)

add_executable(${PROJECT_NAME} ${SRCS})

```
