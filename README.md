# Teeterbot

A simulated two-wheeled inverted pendulum (self-balancing) robot for ROS 2 and Gazebo. Teeterbot is designed as a teaching platform for control systems, particularly balance control and motor control.

## Overview

Teeterbot is a differential-drive robot that is inherently unstable — like a Segway, it will fall over without active control. Two variants are available:

- **Standard teeterbot** — no stability aids, requires a working balance controller
- **Teeterbot with training wheels** — adds passive support wheels so you can develop and test other behaviors (e.g., navigation) before implementing balance control

## Installation and build (ROS 2 Humble)

These instructions target **Ubuntu 22.04 (Jammy)** with **ROS 2 Humble** and **Gazebo Sim Fortress** (the stack paired with Humble via `ros_gz`).

### Dependencies

Install build tools, the Gazebo Sim plugin SDK, and the ROS–Gazebo bridge packages used by the launch files:

```bash
sudo apt update
sudo apt install python3-colcon-common-extensions ros-dev-tools \
  libgz-sim6-dev libgz-plugin-dev \
  ros-humble-ros-gz-sim ros-humble-ros-gz-bridge
```

You can instead use [rosdep](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Rosdep.html):

```bash
cd /path/to/ws_teeterbot
sudo rosdep install --from-paths src --ignore-src -r -y
```

That uses `teeterbot_gazebo/package.xml` (Humble-conditional keys) to pull `libignition-gazebo6-dev`, plugin dev packages, `ros_gz_sim`, and `ros_gz_bridge`.

### Build

```bash
source /opt/ros/humble/setup.bash
cd /path/to/ws_teeterbot
colcon build
source install/setup.bash
```

Launch files require **`ros_gz_sim`** and **`ros_gz_bridge`** on your prefix path (typically under `/opt/ros/humble` after `apt install`). Always source Humble *before* the workspace overlay so those packages are visible:

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
```

### ROS 2 Humble compatibility (what changed in this repo)

Jazzy and newer use ROS vendor packages (`gz_sim_vendor`, `gz_plugin_vendor`) and CMake targets like `gz-sim::gz-sim`. Those vendor packages are **not** available on Humble, which uses **Gazebo Fortress** (`ignition-gazebo6`, `ignition-plugin1`). The following keeps one codebase working on both:

| Area | Humble (Fortress) behavior |
|------|----------------------------|
| **`teeterbot_gazebo/CMakeLists.txt`** | If `gz_sim_vendor` / `gz_plugin_vendor` are missing, CMake uses `ignition-gazebo6` and `ignition-plugin1` (`register` component) with the matching imported targets. |
| **`teeterbot_gazebo/package.xml`** | Humble: `ignition-gazebo6`, `gz-plugin`. Jazzy: `gz_sim_vendor`, `gz_plugin_vendor`. Launch/runtime: explicit `exec_depend` on `ros_gz_sim` and `ros_gz_bridge` so installs do not rely on the `ros_gz` metapackage alone. |
| **`TeeterbotInterfacePlugin.cpp`** | Fortress headers expose `IGNITION_ADD_PLUGIN` / `IGNITION_ADD_PLUGIN_ALIAS` and `ignerr` / `ignwarn` instead of `GZ_ADD_PLUGIN` and `gzerr` / `gzwarn`. Small preprocessor shims map the `GZ_*` / `gz*` names when the Gazebo-versioned headers do not define them. |

**Note:** World SDF files may still list system plugin filenames for newer Gazebo naming (`gz-sim-*`). If a world fails to load on Fortress, plugin entries may need to use the `ignition-gazebo-*` / Fortress equivalents.

## Launching the Simulator

### Standard teeterbot (requires balance controller)

```bash
ros2 launch teeterbot_gazebo teeterbot.launch.xml
```

### Teeterbot with training wheels

```bash
ros2 launch teeterbot_gazebo teeterbot_training_wheels.launch.xml
```

### Including in your own launch file

To start the teeterbot simulator as part of your own launch file, use an `<include>` tag (XML launch files):

**Standard teeterbot:**

```xml
<?xml version="1.0"?>
<launch>

    <include file="$(find-pkg-share teeterbot_gazebo)/launch/teeterbot.launch.xml" />

    <!-- your nodes here -->

</launch>
```

**Teeterbot with training wheels:**

```xml
<?xml version="1.0"?>
<launch>

    <include file="$(find-pkg-share teeterbot_gazebo)/launch/teeterbot_training_wheels.launch.xml" />

    <!-- your nodes here -->

</launch>
```

## ROS Topics

All topics are under the `/teeterbot` namespace.

### Subscribed Topics (inputs — send commands here)

| Topic | Type | Description |
|-------|------|-------------|
| `/teeterbot/left_speed_cmd` | `std_msgs/msg/Float64` | Commanded left wheel speed (rad/s) |
| `/teeterbot/right_speed_cmd` | `std_msgs/msg/Float64` | Commanded right wheel speed (rad/s) |
| `/teeterbot/left_torque_cmd` | `std_msgs/msg/Float64` | Commanded left wheel torque (N·m) |
| `/teeterbot/right_torque_cmd` | `std_msgs/msg/Float64` | Commanded right wheel torque (N·m) |

**Speed vs. torque commands:** You can command the wheels in either speed mode or torque mode. If both types of commands are sent, whichever has the more recent timestamp takes effect.

### Published Topics (outputs — read sensor data here)

| Topic | Type | Description |
|-------|------|-------------|
| `/teeterbot/imu` | `sensor_msgs/msg/Imu` | IMU data: linear acceleration, angular velocity, orientation |
| `/teeterbot/left_speed` | `std_msgs/msg/Float64` | Measured left wheel speed (rad/s) |
| `/teeterbot/right_speed` | `std_msgs/msg/Float64` | Measured right wheel speed (rad/s) |
| `/teeterbot/fallen_over` | `std_msgs/msg/Bool` | `true` when the robot has tipped past 60° from vertical |
| `/clock` | `rosgraph_msgs/msg/Clock` | Simulation clock (use with `use_sim_time:=true`) |

Wheel speeds and the fallen-over flag are published at **100 Hz**. The IMU publishes at **100 Hz**.

When `/teeterbot/fallen_over` becomes `true`, the motor controllers are reset and stop applying torque. The robot must be reset in Gazebo to continue.

## Package Structure

| Package | Description |
|---------|-------------|
| `teeterbot` | Metapackage |
| `teeterbot_description` | SDF robot model files |
| `teeterbot_gazebo` | Gazebo plugin, launch files, and world files |
