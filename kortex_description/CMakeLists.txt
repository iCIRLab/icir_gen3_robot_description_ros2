cmake_minimum_required(VERSION 3.8)
project(kortex_description)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

# 📂 보통 여기엔 launch 폴더가 없거나, meshes/urdf만 중요함.
# 에러 나면 없는 폴더(launch 등)는 지워주면 됨!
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