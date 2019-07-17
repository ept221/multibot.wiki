## Introduction
Multibot is a ROS Kinetic package that allows for the simulation of multiple turtlebots in Gazebo, each with their own navigation stack, sharing a common map, and all visualized in rviz.

## Theory
Multibot works by loading multiple turtlebots into gazebo each inside their own namespace and with their own unique transform prefix. A common map is shared by the turtlebots so that rviz can properly compute transforms between the bots and display them all simultaneously.

### Launch File Structure

The main launch file is _start.launch_. It is responsible for loading all other launch files and starting the rviz node. First, _start.launch_ includes `world.launch` which creates the Gazebo world, and then includes one or more _single.launch_ files to spawn a robot into the world. Finally, _start.launch_ runs an rviz node to visualize the system. All major components of each _single.launch_ file are wrapped in their own unique namespace.

```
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
```