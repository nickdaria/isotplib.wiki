To comply with ISO spec and to prevent failed transmissions as a result of filling the transmit buffer, you should wait until the frame has been successfully **sent** on the bus before doing the following:
- Calling `isotp_session_can_tx` again
- Starting the requested separation timer

An important distinction to make is that many CAN peripherals have a transmit buffer, so calling `hal_send` typically returns before the message is actually sent.

This causes two major issues:
1. Large transmissions will fill your transmit buffer and not be sent when an un-throttled flow control request is received (`0x30 0x00 0x00`).
2. Devices that request separation time get an inconsistent result as the timing is being done between internal requests as opposed to physical frame transmissions

The ideal flow is this:
1. `isotp_session_can_tx` populates a frame to send and a requested separation time
2a. The user sends the frame with a **blocking** transmit function
2b. The user adds the frame to the transmit queue and does not continue anything in this sequence until it's sent
3. Upon successful broadcast to the CAN bus, the requested separation timer is started/set
4. `isotp_session_can_tx` can be used again