cmake_minimum_required(VERSION 3.14)
project(tron2b_dam_description)

find_package(ament_cmake REQUIRED)

install(DIRECTORY meshes xacro DESTINATION share/${PROJECT_NAME})
install(FILES LICENSE README.md DESTINATION share/${PROJECT_NAME})

ament_package()
