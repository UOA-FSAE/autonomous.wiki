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

