This page provides some tips for setting up a robot in ROS2. It is not a tutorial but gives some scattered suggestions. 

# Use xacro to organize urdf, srdf, etc.

For example, for robot `ur_robotiq_rs`, we create a `ur_robotiq_rs_macro.urdf.xacro` to describe it. Inside this file, we put `xacro macro` of universal robot arm, robotiq gripper and realsense camera together to make a new robot: `ur_robotiq_rs`. Xacro param is used to extend the capability. `ur_robotiq_rs` is also defined as a `xacro macro` for the convenience of re-use in other xacro files. 