# ROS 2 Autonomous Navigation System for Omni-directional Robot

**Pham Duc Huy** | Student ID: 23134026  
pduchuy1602@gmail.com | Ho Chi Minh University of Technology and Engineering

---

## Project Summary

Development of an autonomous navigation system for a 4-wheel omni-directional robot (Mecanum drive) operating in a complex hospital simulation environment. Built from scratch using ROS 2 Jazzy with Nav2 stack in Gazebo simulation.

**Key Achievement:** Successfully implemented real-time path planning and obstacle avoidance in confined spaces (hospital corridors), achieving smooth navigation with dynamic obstacle detection and avoidance.

---

## Technical Stack

| Category | Technologies |
|----------|-------------|
| **ROS 2** | Jazzy, Nav2, rclpy, rclcpp |
| **Navigation** | Smac A*, MPPI Controller, Rotation Shim Controller, BT Navigator |
| **Localization** | AMCL, EKF (robot_localization), SLAM (Cartographer) |
| **Simulation** | Gazebo, ROS-GZ Bridge |
| **Sensors** | LiDAR (SICK TiM551 x2), RealSense D435, IMU (100Hz) |
| **Tools** | RViz, TF, CMake, Python, C++ |

---

## Key Responsibilities & Implementation

### 1. Robot Model Development
- Created 4-wheel Mecanum drive URDF model (~34kg, 0.71m x 0.49m)
- Integrated dual LiDAR sensors (270° FOV, 25m range each) for 360° coverage
- Configured RGB-D camera and IMU for comprehensive sensing

### 2. Navigation Stack Implementation
- **Global Planner:** Configured Smac A* with footprint-aware path planning
- **Local Controller:** Implemented MPPI trajectory sampling (thousands of trajectories/second)
- **Rotation Shim:** Added for smooth initial orientation adjustment
- **Collision Prevention:** Built real-time collision monitoring with speed reduction

### 3. Sensor Fusion & Localization
- Combined LiDAR (front/rear), IMU, and wheel odometry using Extended Kalman Filter
- Configured multi-layer costmap (Static + Voxel + Inflation)
- Implemented AMCL for accurate localization in dynamic environment

### 4. Additional Features
- Built custom RViz GUI for manual/autonomous mode control
- Implemented autonomous patrol system using Genetic Algorithm for optimal room visit sequencing

---

## Project Structure

```
robot_omni/
├── config/          # YAML configuration files (Nav2, EKF, controllers)
├── launch/          # ROS 2 launch files for different modes
├── maps/            # Pre-built occupancy grid maps
├── meshes/          # 3D models for Gazebo simulation
├── urdf/            # Robot description files
├── worlds/          # Gazebo world files (hospital environment)
└── rviz/            # RViz configuration files
```

---

## Running the Project

```bash
# Build workspace
cd ~/ros2_ws && colcon build

# Launch localization & navigation
source install/setup.bash
ros2 launch robot_omni localization_launch.py

# Run SLAM for mapping
ros2 launch robot_omni slam.py

# Save generated map
ros2 run nav2_map_server map_saver_cli -f my_map
```

---

## Technical Challenges & Solutions

1. **360° LiDAR Coverage:** Single LiDAR had blind spots → Installed dual LiDAR (front/rear) with merged data
2. **Narrow Corridor Navigation:** Standard planners failed in tight spaces → Configured footprint-aware planning with inflation tuning
3. **Dynamic Obstacle Avoidance:** Static maps insufficient → Integrated voxel layer for real-time obstacle tracking
4. **Orientation Stability:** Robot drifted in rotation → Added IMU fusion via EKF with proper covariance tuning

---

## Future Improvements

- Multi-floor navigation with elevator integration
- People tracking using YOLOv8 for dynamic obstacle prediction
- Integration with hospital management system API
- Edge computing for onboard deep learning inference

---

## References

- [Nav2 Documentation](https://docs.nav2.org)
- [AWS Hospital World](https://github.com/aws-robotics/aws-robomaker-hospital-world)
- [PAL Robotics Omni Base](https://github.com/pal-robotics-fork/omni_base)

---

*This project was developed as part of my undergraduate thesis in Robotics and Automation at Ho Chi Minh University of Technology and Engineering.*