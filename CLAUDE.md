# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

ROS 2 (Jazzy) workspace for the **Yahboom ROSMASTER X3** mecanum-wheel mobile robot. Supports simulation (Gazebo), omnidirectional control, Nav2 navigation, EKF localization, and AprilTag-based docking.

All packages live under `yahboom_rosmaster-main/` inside the workspace root.

## Build Commands

```bash
# Source ROS 2 environment first
source /opt/ros/jazzy/setup.bash

# Build entire workspace
cd /home/aryan/Desktop/ros2_ws
colcon build --symlink-install

# Build a single package
colcon build --symlink-install --packages-select <package_name>

# Source the workspace overlay
source install/setup.bash
```

## Running the System

```bash
# Full simulation launch (Gazebo + navigation + localization + controllers)
ros2 launch yahboom_rosmaster_bringup rosmaster_x3_navigation.launch.py

# Gazebo simulation only
ros2 launch yahboom_rosmaster_gazebo yahboom_rosmaster.gazebo.launch.py

# Robot state publisher (TF broadcasting)
ros2 launch yahboom_rosmaster_description robot_state_publisher.launch.py

# EKF localization
ros2 launch yahboom_rosmaster_localization ekf_gazebo.launch.py

# Docking
ros2 launch yahboom_rosmaster_docking apriltag_dock_pose_publisher.launch.py
```

## Testing

```bash
# Run all tests
colcon test
colcon test-result --verbose

# Run tests for a single package
colcon test --packages-select <package_name>
colcon test-result --verbose --packages-select <package_name>

# Run a specific C++ test (after building)
ros2 run yahboom_rosmaster_system_tests square_mecanum_controller

# Run navigation test
ros2 run yahboom_rosmaster_navigation test_nav_to_pose.py
```

## Package Architecture

```
yahboom_rosmaster-main/
├── yahboom_rosmaster/              # Metapackage (declares all others as deps)
├── mecanum_drive_controller/       # ROS 2 Control plugin (C++) — omnidirectional drive
├── yahboom_rosmaster_msgs/         # Custom messages: SetCleaningState.srv, TimedRotation.action
├── yahboom_rosmaster_description/  # URDF/xacro robot model + meshes + controller YAML
├── yahboom_rosmaster_bringup/      # Top-level launch files, controller loading
├── yahboom_rosmaster_gazebo/       # Gazebo worlds/models + ROS-Gazebo bridge config
├── yahboom_rosmaster_localization/ # robot_localization EKF config
├── yahboom_rosmaster_navigation/   # Nav2 params + Python nav scripts
├── yahboom_rosmaster_docking/      # AprilTag docking (C++ pose publisher + launch)
└── yahboom_rosmaster_system_tests/ # C++ system test nodes
```

## Key Architecture Notes

**Controller Plugin:** `mecanum_drive_controller` is a `ros2_control` hardware interface plugin. It subscribes to `cmd_vel` (geometry_msgs/Twist) and publishes wheel commands to 4 mecanum wheels, plus odometry. Config lives in `yahboom_rosmaster_description/config/rosmaster_x3/ros2_controllers.yaml`.

**URDF is xacro-based:** The robot model at `yahboom_rosmaster_description/urdf/robots/rosmaster_x3.urdf.xacro` includes modular xacros for mecanum wheels (`mech/`), sensors (`sensors/` — RealSense + RPLiDAR), and `ros2_control` interfaces (`control/`).

**Gazebo bridging:** Topic/service bridging between ROS 2 and Gazebo Harmonic uses `ros_gz_bridge` configured via `yahboom_rosmaster_gazebo/config/ros_gz_bridge.yaml`. Images use `ros_gz_image` for the RealSense camera.

**Navigation stack:** Nav2 with regulated pure pursuit controller, slam_toolbox for SLAM, and pre-built maps for `cafe` and `house` worlds in `yahboom_rosmaster_navigation/maps/`.

**Sensor fusion:** `robot_localization` EKF fuses wheel odometry and IMU data. Config at `yahboom_rosmaster_localization/config/ekf.yaml`.

**Docking:** AprilTag family `36h11` markers. `detected_dock_pose_publisher` (C++) detects dock pose via TF transforms and publishes it for Nav2 docking behavior.

## Robot Physical Parameters

- Wheel radius: 0.0325 m
- Wheel base (front-back): 0.16 m
- Wheel separation (left-right): 0.169 m
- ROS 2 distribution: **Jazzy** (Ubuntu 24.04 Noble)

## Custom Interfaces (yahboom_rosmaster_msgs)

- **`SetCleaningState.srv`** — `bool state` → `bool success, string message`
- **`TimedRotation.action`** — Goal: `float64 angular_velocity, float64 duration`; Result: `bool success, float64 actual_duration`; Feedback: `float64 elapsed_time, string status`

## VS Code / IntelliSense

The workspace has `.vscode/c_cpp_properties.json` configured for ROS 2 Jazzy include paths and C++14 standard. Python paths are configured in `.vscode/settings.json` pointing to `install/` overlay packages.
