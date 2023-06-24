# moa_controllers pkg
list of all interfaces between software and hardware components

## ack_to_can node
### Description
* This node takes incoming stamped ackermann messages and converts them to CAN messages
* stamped ackermann messages are only converted and sent if the data is within predefined limits

### Inputs
Stamped ackermann messages - https://github.com/ros-drivers/ackermann_msgs/blob/master/msg/AckermannDriveStamped.msg

### Outputs
Stamped CAN message - moa_msgs/msg/CANStamped


## as_status node
### Description
* This node takes hardware states and mission states to determine the state of the autonomous system 
* Follows Figure 17 from T14 of [FSG Rules](https://www.formulastudent.de/fileadmin/user_upload/all/2023/rules/FS-Rules_2023_v1.1.pdf)

### Inputs
* [Stamped ackermann messages](https://github.com/ros-drivers/ackermann_msgs/blob/master/msg/AckermannDriveStamped.msg)
* [Stamped Hardware State message]()
* [Stamped Mission State message]()

### Outputs
* AS Status code 
* Possible AS states:
| Node Output | Status       |
|-------------|--------------|
| 0           | AS Finished  |
| 1           | AS Emergency |
| 2           | AS Ready     |
| 3           | AS Driving   |
| 4           | AS Off       |
 |
