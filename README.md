# rosmaster-x3-gazebo-jazzy

ROS 2 Jazzy simulation of the Yahboom ROSMASTER X3 mecanum-wheel robot in Gazebo with Nav2, EKF localization, and AprilTag docking.

![Gazebo Simulation](ros2_gazebo_rosmaster_x3.png)

![Robot in Cafe World](ros2_gazebo_robot_in_cafe.png)

---

## Requirements

- Ubuntu 24.04 (Noble)
- ROS 2 Jazzy
- Gazebo Harmonic

Install dependencies:

```bash
sudo apt-get install -y \
  ros-jazzy-ros2-control ros-jazzy-ros2-controllers ros-jazzy-controller-manager \
  ros-jazzy-gz-ros2-control ros-jazzy-gz-ros2-control-demos \
  ros-jazzy-ros-gz ros-jazzy-ros-gz-bridge ros-jazzy-ros-gz-image ros-jazzy-ros-gz-sim \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-nav2-simple-commander \
  ros-jazzy-slam-toolbox ros-jazzy-robot-localization \
  ros-jazzy-apriltag-ros ros-jazzy-apriltag-msgs \
  ros-jazzy-image-proc ros-jazzy-image-view \
  ros-jazzy-xacro ros-jazzy-tf-transformations \
  ros-jazzy-rqt-robot-steering ros-jazzy-rviz-imu-plugin \
  ros-jazzy-backward-ros ros-jazzy-generate-parameter-library \
  ros-jazzy-realtime-tools ros-jazzy-hardware-interface \
  ros-jazzy-hardware-interface-testing ros-jazzy-controller-interface \
  ros-jazzy-ros2-control-test-assets ros-jazzy-pal-statistics-msgs
```

---

## Build

```bash
cd ~/Desktop/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --allow-overriding mecanum_drive_controller
source install/setup.bash
```

---

## Launch Simulation

```bash
source /opt/ros/jazzy/setup.bash
source ~/Desktop/ros2_ws/install/setup.bash

ros2 launch yahboom_rosmaster_gazebo yahboom_rosmaster.gazebo.launch.py \
    enable_odom_tf:=true \
    headless:=False \
    load_controllers:=true \
    world_file:=cafe.world \
    use_rviz:=true \
    use_robot_state_pub:=true \
    use_sim_time:=true \
    x:=0.0 y:=0.0 z:=0.20
```

Available worlds: `cafe.world`, `house.world`, `empty.world`, `pick_and_place_demo.world`

> For `house.world` use `z:=0.05` instead of `z:=0.20`

---

## Control the Robot

In a new terminal (after sourcing ROS 2 and the workspace):

```bash
# Move forward
ros2 topic pub /mecanum_drive_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: ''}, twist: {linear: {x: 0.05, y: 0.0, z: 0.0}, angular: {z: 0.0}}}"

# Strafe left (mecanum-only)
ros2 topic pub /mecanum_drive_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: ''}, twist: {linear: {x: 0.0, y: 0.05, z: 0.0}, angular: {z: 0.0}}}"

# Rotate
ros2 topic pub /mecanum_drive_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: {frame_id: ''}, twist: {linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {z: 0.4}}}"
```

---

## Packages

| Package | Description |
|---|---|
| `mecanum_drive_controller` | ROS 2 Control plugin for omnidirectional mecanum drive |
| `yahboom_rosmaster_description` | URDF/xacro robot model, meshes, and controller config |
| `yahboom_rosmaster_bringup` | Top-level launch files |
| `yahboom_rosmaster_gazebo` | Gazebo worlds, models, and ROS-Gazebo bridge |
| `yahboom_rosmaster_navigation` | Nav2 config and Python navigation scripts |
| `yahboom_rosmaster_localization` | EKF sensor fusion (robot_localization) |
| `yahboom_rosmaster_docking` | AprilTag-based autonomous docking |
| `yahboom_rosmaster_msgs` | Custom service and action definitions |
| `yahboom_rosmaster_system_tests` | System test nodes |

---

## Robot Specs

- **Drive:** Mecanum wheel (omnidirectional — X, Y, rotation)
- **Sensors:** Intel RealSense camera, RPLiDAR
- **Wheel radius:** 0.0325 m | **Wheel base:** 0.16 m | **Wheel separation:** 0.169 m
- **ROS 2:** Jazzy | **Simulator:** Gazebo Harmonic

---

*Based on the [Yahboom ROSMASTER X3](https://www.yahboom.net) platform and the tutorial by [Automatic Addison](https://automaticaddison.com).*
