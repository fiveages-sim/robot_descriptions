cmake_minimum_required(VERSION 3.14)
project(hy7_description)

find_package(ament_cmake REQUIRED)

install(DIRECTORY xacro meshes config
        DESTINATION share/${PROJECT_NAME}
        PATTERN "__pycache__" EXCLUDE
        PATTERN "*.pyc" EXCLUDE)
install(FILES README.md DESTINATION share/${PROJECT_NAME})

ament_package()
