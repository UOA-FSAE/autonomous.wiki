# moa_drivers pkg
list

## can_interface_jnano Node

### Description
ROS node to convert messages in the CANbus to raw CANStamped ROS2 messages.

### Input
Reads CAN data from the CANbus every 0.05ms

### Output
Publishes each CAN message onto `/raw_can` topic.

Service `publish_can_data`

## can_decoder_jnano Node

### Description
Decode raw CANStamped messages into messages useful for inferring the car's status.

### Input
Reads from `/raw_can` topic.

### Output
* battery status onto `/battery_state` as `BatteryState` msg
* drive status onto `/drive_status` as `AckermannStamped` msg
* glv status onto `/glv_state` as `BatteryState` msg
