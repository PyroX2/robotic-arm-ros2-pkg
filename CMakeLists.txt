cmake_minimum_required(VERSION 3.16)
project(custom_robot)


find_package(ros2_control_cmake REQUIRED)
find_package(hardware_interface REQUIRED)

# find dependencies
set(THIS_PACKAGE_INCLUDE_DEPENDS
hardware_interface
pluginlib
rclcpp
rclcpp_lifecycle
)


## COMPILE
add_library(
  custom_robot
  SHARED
  hardware/rrrbot.cpp
)
target_compile_features(custom_robot PUBLIC cxx_std_17)
target_include_directories(custom_robot PUBLIC
$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/hardware/include>
$<INSTALL_INTERFACE:include/custom_robot>
)
target_link_libraries(custom_robot PUBLIC
  hardware_interface::hardware_interface
  pluginlib::pluginlib
  rclcpp::rclcpp
  rclcpp_lifecycle::rclcpp_lifecycle
)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
# uncomment the following section in order to fill in
# further dependencies manually.
# find_package(<dependency> REQUIRED)

# INSTALL
install(
  DIRECTORY hardware/include/
  DESTINATION include/custom_robot
)

install(
  DIRECTORY launch custom_robot_control urdf
  DESTINATION share/custom_robot
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  # the following line skips the linter which checks for copyrights
  # comment the line when a copyright and license is added to all source files
  set(ament_cmake_copyright_FOUND TRUE)
  # the following line skips cpplint (only works in a git repo)
  # comment the line when this package is in a git repo and when
  # a copyright and license is added to all source files
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
