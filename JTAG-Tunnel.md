The JTAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.



ROUGH DRAFT OF THE PROTOCOL, UNFINISHED


# Frame Format

## Control / Base frame

|   1 |   1 |       10 |      10 |           10 |   |               1 |          23 |               8 |
|-----|-----|----------|---------|--------------|---|-----------------|-------------|-----------------|
| ACK | NAK | SEQUENCE | CREDITS | ACK_SEQUENCE |   | PAYLOAD_PRESENT | RESERVED_23 | HEADER_CHECKSUM |


* ACK (1 bit): Frame contains an acknowledgement
* NAK (1 bit): Frame contains a negative acknowledgement
* SEQUENCE (10 bits): Frame sequence number (0-1023)
* CREDITS (10 bits): Number of 32bit words left in the receiver's buffer
* ACK_SEQUENCE (10 bits): Frame sequence number being ACKd or NAKd
* PAYLOAD_PRESENT (1 bit): Frame is extended and contains a payload section
* RESERVED_23 (23 bits): Padding to extend the frame to fit in a 32bit word
* HEADER_CHECKSUM (8 bits): CRC-8 checksum of the frame header (ACK+NAK+SEQUENCE+CREDITS+ACK_SEQUENCE+PAYLOAD_PRESENT+RESERVED_23)

## Data / Extended frame

|   1 |   1 |       10 |      10 |           10 |   |               1 |   1 |   1 |     10 |          11 |               8 |   |     ... |   |               32 |
|-----|-----|----------|---------|--------------|---|-----------------|-----|-----|--------|-------------|-----------------|---|---------|---|------------------|
| ACK | NAK | SEQUENCE | CREDITS | ACK_SEQUENCE |   | PAYLOAD_PRESENT | RPC | DMA | LENGTH | RESERVED_11 | HEADER_CHECKSUM |   | PAYLOAD |   | PAYLOAD_CHECKSUM |


* ACK (1 bit): Frame contains an acknowledgement
* NAK (1 bit): Frame contains a negative acknowledgement
* SEQUENCE (10 bits): Frame sequence number (0-1023)
* CREDITS (10 bits): Number of 32bit words left in the receiver's buffer
* ACK_SEQUENCE (10 bits): Frame sequence number being ACKd or NAKd
* PAYLOAD_PRESENT (1 bit): Frame is extended and contains a payload section
* RPC (1 bit): RPC payload
* DMA (1 bit): DMA payload
* LENGTH (10 bits): Number of 32bit words in the PAYLOAD section
* RESERVED_11 (11 bits): Padding to extend the frame to fit in a 32bit word
* HEADER_CHECKSUM (8 bits): CRC-8 checksum of the frame header (ACK+NAK+SEQUENCE+CREDITS+ACK_SEQUENCE+PAYLOAD_PRESENT+RPC+DMA+LENGTH+RESERVED_11)
* PAYLOAD (variable): Packet data
* PAYLOAD_CHECKSUM (32 bits): CRC-32 of the extended section (PAYLOAD)


## Frame Description

Each control frame header consists of the ACK, NAK, SEQUENCE, CREDITS, ACK_SEQUENCE, PAYLOAD_PRESENT, RESERVED_23, and HEADER_CHECKSUM.

Each extended frame consists of the control frame as a header base, and extends it to add the PAYLOAD and PAYLOAD_CHECKSUM sections. It also uses part of the RESERVED_23 section to add RPC, DMA, and LENGTH sections. The RESERVED_11 section is then used in place of the RESERVED_23 section.

The ACK and NAK bits are used in a one-hot configuration except for the first frame where neither side has received a frame yet. The ACK bit is set when the ACK_SEQUENCE is acknowledging a properly received frame. The NAK bit is set when the ACK_SEQUENCE is acknowledging an improperly received or missed frame.

The SEQUENCE is used to show which frame in the serial stream it is. This is used to ACK or NAK received frames, and used to check that all frames come in the correct order, and none are missing.

The CREDITS section is used to report how many 32bit words of free space are left in the receive buffer. This is used to implement a flow control mechanism to buffer packets on the debugger side until the DUT has enough buffer space to receive the next frame. This section can be ignored on the DUT side, as the debugger should not have a limmited buffer space.

The ACK_SEQUENCE section is used to identify which frame is being ACKd or NAKd. If this is the first frame in a session then this is expected to be zero.

The PAYLOAD_PRESENT bit is used to indicate if the frame is extended and contains a PAYLOAD and PAYLOAD_CHECKSUM sections. This also means some of the normally RESERVED bits are used for more header information for the PAYLOAD. (RPC, DMA, and LENGTH)

The RESERVED_23 section is used as padding to fill out the control frame to the 32bit word boundary and is expected to be set to zero. This section is used __ONLY__ in control frames, and is replaced with RESERVED_11 in extended frames.

The RESERVED_11 section is used as padding to fill out the extended frame to the 32bit word boundary and is expected to be set to zero. This section is used __ONLY__ in extended frames, and is replaced with RESERVED_23 in control frames.

The RPC and DMA bits are used in a one-hot configuration in to indicate what type of packet the PAYLOAD contains. These bits are __ONLY__ used in the extended frames, otherwise they are part of the RESERVED_23 section.

The LENGTH section is used to indicate how many 32bit words long the PAYLOAD section is. This section is __ONLY__ used in the extended frames, otherwise this section is part of the RESERVED_23 section.

The HEADER_CHECKSUM is the CRC-8 of the preceding 56 bits that comprise the frame header.

The PAYLOAD section holds one or more 32bit aligned words of packet data. This section __ONLY__ exists in extended frames.

The PAYLOAD_CHECKSUM section holds the CRC-32 of the PAYLOAD section. This section __ONLY__ exists in extended frames.
