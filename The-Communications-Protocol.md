The communications protocol used by the device was deliberately kept simple and short - essentially any host-side software really needs to listen for these messages and process the data contained within the reports as described below. 

# Packet/Report Format
There are basically two packet/report "types" defined - button press reports and button release reports. Button press reports are emitted when a button is (de)pressed and button release reports are emitted when a button is..well, released. Recall that the device is meant to be operated in such a way that only a single button is ever pressed (or released) at a time, so the ideal flow is:
(User Presses Button) -> (Button Press report emitted)
(User Releases Button) -> (Button Release report emitted)

A Button Press report is structured as follows:
[0x40 x 0x00 0x00 0x00 0x00 0x00 0x00]

Each report (Button Press/Button Release) is composed of 8 bytes. For the Button Press report as shown above, the first byte will always be 0x40. That is essentially a "tag" or "type" field indicating that this is a Button Press. The second byte (shown as x above) specifies which of the buttons (1-8 in decimal, or 0x01-0x08 in hex) was pressed. The remaining six bytes are all 0x00 and can safely be ignored.

A Button Release report is structured as follows:
[0x41 x 0x00 0x00 0x00 0x00 0x00 0x00]

Similar to the Button Press report, the first byte is a "tag" or "type" field which will always be 0x41 for a Button Release report. The second byte once again indicates which of the buttons was released.

# Examples

When a user presses button 5, this report is emitted:
[0x40 0x05 0x00 0x00 0x00 0x00 0x00 0x00]

And when button 5 is released, this report is emitted:
[0x41 0x05 0x00 0x00 0x00 0x00 0x00 0x00]

Pressing more than one button is undefined/undocumented and strange things will happen.
