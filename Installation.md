# Environment

* Ubuntu 22.04
* ROS2 Humble

# Dependence

Before building the project, make sure you have the following dependences installed. 

* [moveit2](https://moveit.picknik.ai/main/index.html)
* [ros2_control](https://control.ros.org/master/index.html)
* gazebo ros pkgs: `sudo apt install ros-humble-gazebo-ros-pkgs`
* [Universal_Robots_ROS2_Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble), you can download it as guided [here](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble?tab=readme-ov-file#install-from-binary-packages). `ur_moveit_config` should also be installed: `sudo apt install ros-humble-ur-moveit-config`
* [Intel® RealSense™ SDK 2.0](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages) and [Intel® RealSense™ ROS2 wrapper](https://github.com/IntelRealSense/realsense-ros)


There are some other dependences needed in each subproject. Please refer to the corresponding pages.