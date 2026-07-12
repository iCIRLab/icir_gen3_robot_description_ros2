cmake_minimum_required(VERSION 3.8)
project(kortex_description)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

install(DIRECTORY
  arms
  grippers
  launch
  multiple_robots
  robots
  rviz
  script
  DESTINATION share/${PROJECT_NAME}
)

ament_package()