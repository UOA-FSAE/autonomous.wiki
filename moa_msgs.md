# moa_msgs pkg

list of all custom msg, srv and actions used on the car and what they are used for.

## msg

* CAN, id, is_rtr, and an array of 8 bytes of data. Used to represent every can frame.
* CANStamped, Stamed header on CAN msg so that we can track timings of msgs.

## srv

* CANSendReq, A can msg in the req and a send bool is returned.

## deps

Depends on std_msgs pkg