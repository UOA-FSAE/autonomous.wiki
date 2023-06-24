# moa_controllers pkg
list of all interfaces between software and hardware components

## ack_to_can node
### Description
* This node takes incoming stamped ackermann messages and converts them to CAN messages
* stamped ackermann messages are only converted and sent if the data is within predefined limits

### Inputs
* [Stamped ackermann messages](https://github.com/ros-drivers/ackermann_msgs/blob/master/msg/AckermannDriveStamped.msg)
  * Topic = cmd_vel

### Outputs
* [Stamped CAN message](https://github.com/UOA-FSAE/autonomous/blob/main/src/moa/moa_msgs/msg/CANStamped.msg)
  * Topic = pub_raw_can
  * CAN Contents (bytewise)
    * 0 : speed
    * 1 : acceleration
    * 2 : jerk
    * 3-4 : steering angle
    * 5 : steering angle velocity
    * 6-7: null

### Launching
* Launch file code
```
launch_ros.actions.Node(
    package='moa_controllers',
    executable='ack_to_can_node',
    name='ack_to_can_node')
```
* Terminal command
```
ros2 run moa_controllers ack_to_can_node
```

-----------------------

## as_status node
### Description
* This node takes hardware states and mission states to determine the state of the autonomous system 
* Follows the logic in Figure 17 from T14 of [FSG Rules](https://www.formulastudent.de/fileadmin/user_upload/all/2023/rules/FS-Rules_2023_v1.1.pdf)

### Inputs
* [Stamped ackermann messages](https://github.com/ros-drivers/ackermann_msgs/blob/master/msg/AckermannDriveStamped.msg)
  * Topic = moa/curr_vel 
* [Stamped Hardware State message]()
  * Topic = moa/hardware_state
* [Stamped Mission State message]()
  * Topic = mission_status

### Outputs
* AS Status code 
  * Topic = as_status 
* Possible AS states:
  * 0 : AS finished
  * 1 : AS emergency
  * 2 : AS ready
  * 3 : AS driving
  * 4 : AS off

### Launching
* Launch file code
```
launch_ros.actions.Node(
    package='moa_controllers',
    executable='as_status_node',
    name='as_status_node')
```
* Terminal command
```
ros2 run moa_controllers as_status_node
```