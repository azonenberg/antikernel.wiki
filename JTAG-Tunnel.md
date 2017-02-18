The JTAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.



ROUGH DRAFT OF THE PROTOCOL

# Frame Format

## Control / Base frame

    (   1 ) (   1 ) (       10 ) (      10 ) (           10 ) || (               1 ) (               8 ) (          23 )
    [ ACK ] [ NAK ] [ SEQUENCE ] [ CREDITS ] [ ACK_SEQUENCE ] || [ PAYLOAD_PRESENT ] [ HEADER_CHECKSUM ] [ RESERVED_23 ]


* ACK (1 bit): Frame contains an acknowledgement
* NAK (1 bit): Frame contains a negative acknowledgement
* SEQUENCE (10 bits): Frame sequence number (0-1023)
* CREDITS (10 bits): Number of 32bit words left in the receiver's buffer
* ACK_SEQUENCE (10 bits): Frame sequence number being ACKd or NAKd
* PAYLOAD_PRESENT (1 bit): Frame is extended and contains a payload section
* HEADER_CHECKSUM (8 bits): CRC-8 checksum of the frame header (ACK+NAK+SEQUENCE+CREDITS+ACK_SEQUENCE+PAYLOAD_PRESENT)
* RESERVED_23 (23 bits): Padding to extend the frame to fit in a 32bit word

## Data / Extended frame

    (   1 ) (   1 ) (       10 ) (      10 ) (           10 ) || (               1 ) (               8 ) (          11 ) (   1 ) (   1 ) (     10 ) || (     ... ) || (               32 )
    [ ACK ] [ NAK ] [ SEQUENCE ] [ CREDITS ] [ ACK_SEQUENCE ] || [ PAYLOAD_PRESENT ] [ HEADER_CHECKSUM ] [ RESERVED_11 ] [ RPC ] [ DMA ] [ LENGTH ] || [ PAYLOAD ] || [ PAYLOAD_CHECKSUM ]


* ACK (1 bit): Frame contains an acknowledgement
* NAK (1 bit): Frame contains a negative acknowledgement
* SEQUENCE (10 bits): Frame sequence number (0-1023)
* CREDITS (10 bits): Number of 32bit words left in the receiver's buffer
* ACK_SEQUENCE (10 bits): Frame sequence number being ACKd or NAKd
* PAYLOAD_PRESENT (1 bit): Frame is extended and contains a payload section
* HEADER_CHECKSUM (8 bits): CRC-8 checksum of the frame header (ACK+NAK+SEQUENCE+CREDITS+ACK_SEQUENCE+PAYLOAD_PRESENT)
* RESERVED_11 (11 bits): Padding to extend the frame to fit in a 32bit word

* RPC (1 bit): RPC payload
* DMA (1 bit): DMA payload
* LENGTH (10 bits): Number of 32bit words in the PAYLOAD section
* PAYLOAD (variable): Packet data
* PAYLOAD_CHECKSUM (32 bits): CRC-32 of the extended section (RPC+DMA+LENGTH+PAYLOAD)
