cmake_minimum_required(VERSION 3.8)
project(icir_gen3_description) # package.xml 이름이랑 일치해야 함

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 1. 빌드 도구 찾기
find_package(ament_cmake REQUIRED)

# 2. 로봇 데이터(URDF, Mesh 등) 설치하기
# 폴더 안에 없는 건 빼도 되는데, 보통 description 패키지엔 다 있음
install(DIRECTORY
  6dof
  7dof
  DESTINATION share/${PROJECT_NAME}
)

# 3. 마무리 (필수)
ament_package()