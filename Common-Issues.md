**Problem:** Multi-frame transfers get cut off after a few frames

See [this page](https://github.com/nickdaria/isotplib/wiki/Implementation-%E2%80%90-Frame-tx-timing)
 - **Issue:** You are likely filling up your transmit buffer by firing off all of the frames immediately with an unthrottled flow control (0x30 0x00 0x00)
 - **Verification:** Send a flow control with some separation time or block size
 - **Fix (recommended):** Do not call `isotp_can_tx` or begin separation timer until the you get a successful transmit result from your CAN peripheral
 - **Fix (quick):** Increase your transmit buffer size

**Problem:** I am trying to poll the result in a loop using `session.state == ISOTP_SESSION_RECEIVED`, but it never gets hit
 - **Issue:** if the `transmission_rx` callback is not assigned, the library will automatically reset the session to idle - throwing away the received data. This is done to allow for implementations that only send transmissions to work.
 - **Solution:** Bind the `transmission_rx` callback to an empty function `void isotp_rx(void* context) {}` so the library continues blocking the session

**Problem:** I receive one transmission, but it doesn't respond anymore after that until the program resets
 - **Issue:** When a message is fully received, the library holds until you are done working with the data. It is your responsibility to reset the session to idle when you are done with it.
 - **Solution:** Call `isotp_session_idle(&session)` in your callback/polling code