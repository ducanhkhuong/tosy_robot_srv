cmake_minimum_required(VERSION 3.5)
project(tosy_robot_srv)

if(NOT CMAKE_C_STANDARD)
  set(CMAKE_C_STANDARD 99)
endif()

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

find_package(rosidl_default_generators REQUIRED)

find_package(geometry_msgs REQUIRED)

# ==================================================
# Generate Services
# ==================================================

rosidl_generate_interfaces(${PROJECT_NAME}

  "srv/DetectObject.srv"
  "srv/MoveArm.srv"

  DEPENDENCIES
  geometry_msgs
)

ament_export_dependencies(rosidl_default_runtime)

ament_package()