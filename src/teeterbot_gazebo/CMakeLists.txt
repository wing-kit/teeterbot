cmake_minimum_required(VERSION 3.5)
project(teeterbot_gazebo)

find_package(ament_cmake REQUIRED)

# Jazzy+: ROS vendor packages select the Gazebo Sim version. Humble: Fortress
# via ignition-gazebo6 / ignition-plugin1 (no gz_*_vendor packages).
find_package(gz_sim_vendor QUIET)
if(gz_sim_vendor_FOUND)
  find_package(gz-sim REQUIRED)
  set(TEETERBOT_GZ_SIM_TARGET gz-sim::gz-sim)
else()
  find_package(ignition-gazebo6 REQUIRED)
  set(TEETERBOT_GZ_SIM_TARGET ignition-gazebo6::ignition-gazebo6)
endif()

find_package(gz_plugin_vendor QUIET)
if(gz_plugin_vendor_FOUND)
  find_package(gz-plugin REQUIRED)
  set(TEETERBOT_GZ_PLUGIN_REGISTER_TARGET gz-plugin::register)
else()
  find_package(ignition-plugin1 REQUIRED COMPONENTS register)
  set(TEETERBOT_GZ_PLUGIN_REGISTER_TARGET ignition-plugin1::ignition-plugin1-register)
endif()

include_directories(include)

add_library(TeeterbotInterfacePlugin SHARED
  src/TeeterbotInterfacePlugin.cpp
)
target_link_libraries(TeeterbotInterfacePlugin
  ${TEETERBOT_GZ_SIM_TARGET}
  ${TEETERBOT_GZ_PLUGIN_REGISTER_TARGET}
)

ament_export_libraries(TeeterbotInterfacePlugin)
install(
  TARGETS TeeterbotInterfacePlugin
  DESTINATION lib
)

install(
  DIRECTORY
    config
    launch
    worlds
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
