The JTAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.



EXTREMELY ROUGH DRAFT OF THE LINK LAYER PROTOCOL, INCOMPLETE


Control frame structure:

[TYPE] [SEQUENCE] [CREDITS] [CHECKSUM]

Data frame structure:

( ?? ) (   8    ) (   11  ) (  10  ) (  ...  ) (   16   )
[TYPE] [SEQUENCE] [CREDITS] [LENGTH] [PAYLOAD] [CHECKSUM]


type: ?
sequence: 8
credits: 11
length: 10
payload: variable
checksum: 16 (maybe smaller for control frames?)


TYPE: frame type identifier

SEQUENCE: sequential frame number

LENGTH: payload size

PAYLOAD: packet data

CHECKSUM: CRC of the frame header and payload (control: TYPE + SEQUENCE + CREDITS, data: TYPE + SEQUENCE + CREDITS + LENGTH + PAYLOAD)




The frame TYPEs are as follows:

(Control frame types)
NOP - No Operation
ACK - Acknowledge
NAK - Negative Acknowledge


(Data frame types)
RPC - Remote Procedure Call
DMA - Direct Memory Access



(Control frames)

NOP: No Operation, Idle, Keep Alive, sent when there isn't any data to be transmitted (no ACK)

ACK: Acknowledge that a data frame with SEQUENCE was properly received (no ACK)

NAK: Acknowledge that a data frame with SEQUENCE was NOT properly received and should be retransmited (no ACK)


(Data frames)

RPC: Remote Procedure Call, this frame contains a packet in the PAYLOAD for the RPC network (needs all header sections) (requires ACK)

DMA: Direct Memory Access, this frame contains a packet in the PAYLOAD for the DMA network (needs all header sections) (requires ACK)






Theory of operation:


The on chip debugger framing protocol consists of two different frame formats, the Control Frame format and the Data Frame format.
The difference between the frame types is to allow the small fixed size link layer control commands to not require as much overhead as the larger variable size data frames, and take up less time/bits on the line.

Each control frame header consists of the TYPE, SEQUENCE, CREDITS, and CHECKSUM sections.
Each data frame header consists of the TYPE, SEQUENCE, CREDITS, LENGTH, PAYLOAD, and CHECKSUM sections.

The TYPE section identifies which frame it is, of which there are three Control Frame types (NOP, ACK, NAK), and two Data Frame types (RPC, DMA).

The SEQUENCE section is normally used to mark which frame it is in the serial stream for the NOP, RPC, and DMA frames. On ACK and NAK frames the SEQUENCE section is used to identify which frame it is ACKing or NAKing, and not it's own position in the serial stream. (this can be done as ACK and NAK frames are never ACKd or NAKd themselves so a SEQUENCE is not needed for them)

The CREDITS section is used to report how many bytes of receive buffer space are left on the transmitter's side. This information is intended to be used by the PC debugger's side to implement flow control and not send frames faster than the on chip debug system can process them. The PC can buffer frames until the DUT is ready to receive them. This section can be ignored on the DUT side from the PC as it's receive buffer size is not limited like an FPGA implementation would be.

The LENGTH section indicates the size of the PAYLOAD section in $LENGTH_UNITS. This section is only found in the data frames. (RPC, DMA)

The PAYLOAD section is a variable sized section of up to $MAX_PAYLOAD_SIZE where the packet data is stored. This section is only found in the data frames. (RPC, DMA)

The CHECKSUM section is the $CHECKSUM_SIZE result of running everything in the frame before the CHECKSUM section through the $CHECKSUM_ALGORITHM.
(TODO: use a smaller sized checksum for control frames ?)







This "Link Layer" protocol is designed to be fairly media agnostic, but it's initial use case is via JTAG in an unusual SPIesque mode.
The data clock must be running to receive data in this method, so frames MUST be sent as long as the clock is running.
To this end both sides of the link transmit NOP frames when they do not have any data to transmit. These frames are ignored by both sides other than for keeping frame synchronization, and credit updates.
