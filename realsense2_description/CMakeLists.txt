cmake_minimum_required(VERSION 3.8)
project(realsense2_description)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 1. ROS 2 빌드 시스템
find_package(ament_cmake REQUIRED)

# 2. 파일 설치 (원본에 있던 4개 폴더 그대로!)
# 만약 에러 나면, 실제 폴더에 없는 녀석은 지워주면 됨.
install(DIRECTORY
  launch
  meshes
  rviz
  tests
  urdf
  DESTINATION share/${PROJECT_NAME}
)

# 3. 마무리
ament_package()