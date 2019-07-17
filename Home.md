## Introduction
Multibot is a ROS Kinetic package that allows for the simulation of multiple turtlebots in Gazebo, each with their own navigation stack, sharing a common map, and all visualized in rviz.

## Theory
Multibot works by loading multiple turtlebots into gazebo each inside their own namespace and with their own unique transform prefix. A common map is shared by the turtlebots so that rviz can properly compute transforms between the bots and display them all simultaneously.

## Adjusting Navigation Parameters:
The parameter .yaml files for amcl, movebase, etc. are located in multibot/include/param. One important change from the default perameters is that in the move_base.launch file, the parameter move_base/DWAPlannerROS/max_rot_vel has been lowered to 1.0 instead of the default 5.0. This was done to pervent the turtlebot from oscillating and moving in loops while traveling to its destination.
/** 
start
|
- world
| |
| - *gazebo_ros/launch/empty_world.launch
|
|
|
- single
| |
| - simBot
| | |
| | - kobuki
| |   |
| |   - *turtlebot_bringup/launch/includes/kobuki/bumper2pc.launch.xml
| | 
| - amcl
| |
| - move_base
|   |
|   - *turtlebot_navigation/launch/includes/velocity_smoother.launch.xml
|   |
|   - *turtlebot_navigatoin/launch/includes/safety_controller.launch.xml
|
|
|
- single
  |
  - simBot
  | |
  | - kobuki
  |   |
  |   - *turtlebot_bringup/launch/includes/kobuki/bumper2pc.launch.xml
  | 
  - amcl
  |
  - move_base
    |
    - *turtlebot_navigation/launch/includes/velocity_smoother.launch.xml
    |
    - *turtlebot_navigatoin/launch/includes/safety_controller.launch.xml
*/