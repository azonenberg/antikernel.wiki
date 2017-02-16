The JTAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.



ROUGH DRAFT OF THE PROTOCOL


Control frame structure:

( 2  ) (   10   ) (   10  ) (        10  ) (      8        )
[TYPE] [SEQUENCE] [CREDITS] [ACK_SEQUENCE] [HEADER_CHECKSUM]

Data frame structure:

( 2  ) (   10   ) (   10  ) (        10  ) (  10  ) (      8        ) (  ...  ) (       32       )
[TYPE] [SEQUENCE] [CREDITS] [ACK_SEQUENCE] [LENGTH] [HEADER_CHECKSUM] [PAYLOAD] [PAYLOAD_CHECKSUM]

section bit sizes:

type: 2
sequence: 10
credits: 10
ack_sequence: 10
length: 10
header_checksum: 8
payload: variable number of 32bit words
payload_checksum: 16




TYPE: frame type identifier

SEQUENCE: sequential frame number

CREDITS: 32bit words left in the receive buffer

ACK_SEQUENCE: SEQUENCE number of last good received frame

LENGTH: payload size in 32bit words

HEADER_CHECKSUM: CRC-8 header checksum

PAYLOAD: packet data in 32bit words

PAYLOAD_CHECKSUM: CRC-32 of the payload




The frame TYPEs are as follows:

(Control frame types)

NOP - No Operation
NAK - Negative Acknowledge


(Data frame types)

RPC - Remote Procedure Call
DMA - Direct Memory Access



(Control frames)

NOP: No Operation, Idle, Keep Alive, sent when there isn't any data to be transmitted

NAK: Acknowledge that a data frame with SEQUENCE was NOT properly received and should be retransmitted


(Data frames)

RPC: Remote Procedure Call, this frame contains a packet in the PAYLOAD for the RPC network

DMA: Direct Memory Access, this frame contains a packet in the PAYLOAD for the DMA network




Theory of operation:


The on chip debugger framing protocol consists of two different frame formats, the Control Frame format and the Data Frame format.
The difference between the frame types is to allow the small fixed size control commands to not require as much overhead as the larger variable size data frames, and take up less time/bits on the line.

Each control frame header consists of the TYPE, SEQUENCE, CREDITS, ACK_SEQUENCE, and HEADER_CHECKSUM sections.
Each data frame header consists of the TYPE, SEQUENCE, CREDITS, ACK_SEQUENCE, LENGTH, HEADER_CHECKSUM, PAYLOAD, and PAYLOAD_CHECKSUM sections.

The TYPE section identifies which frame it is, of which there are two Control Frame types (NOP, NAK), and two Data Frame types (RPC, DMA).

The SEQUENCE section is used to mark which frame it is in the serial stream so they can be ACKd. SEQUENCE zero (0) is a special case and can not be used as a SEQUENCE number.

The CREDITS section is used to report how many words of receive buffer space are left on the transmitter's side. This information is intended to be used by the PC debugger's side to implement flow control and not send frames faster than the on chip debug system can process them. The PC can buffer frames until the DUT is ready to receive them. This section can be ignored on the DUT side from the PC as it's receive buffer size is not limited like an FPGA implementation would be.

The ACK_SEQUENCE section is used to ACK a received frame's sequence. This was originally going to be a separate control frame, but was put into each frame to save on overhead for something that is done in response to every packet received. ACK_SEQUENCE zero (0) is a special case meaning that no frame is being ACKd. This case is used for the very first frame (before any frames have been received) and for NAK frames.

The LENGTH section indicates the size of the PAYLOAD section in words. This section is only used for data frames. (RPC, DMA)

The HEADER_CHECKSUM section is the CRC-8 checksum of the frame header. For control frames this is TYPE + SEQUENCE + CREDITS + ACK_SEQUENCE, for data frames this is TYPE + SEQUENCE + CREDITS + ACK_SEQUENCE + LENGTH.

The PAYLOAD section is a variable sized section of up to $MAX_PAYLOAD_SIZE where the packet data is stored. This section is only used for the data frames. (RPC, DMA)

The PAYLOAD_CHECKSUM section is the CRC-32 checksum







This framing protocol is designed to be fairly media agnostic, but it's initial use case is via JTAG in an unusual SPIesque mode.
The data clock must be running to receive data in this mode, so frames MUST be sent as long as the clock is running.
To this end both sides of the link transmit NOP frames when they do not have any data to transmit. These frames do not contain any packet data but keep frame synchronization, update credit status, and contain ACKs.

All properly received frames must be ACKd by putting the received frame's SEQUENCE into the next outgoing frame's ACK_SEQUENCE section. If a frame is received but either of it's checksums fail, then the receiver assumes this frame is corrupt and ignores it. It then transmits a NAK frame with the corrupt frame's expected SEQUENCE number, and ignores all but the expected frame, waiting for it to be properly retransmitted.

If a frame is received with an out of order SEQUENCE number, then a frame is presumed lost. The unexpected frame is ignored, and a NAK containing the expected SEQUENCE is transmitted and begins waiting for the frame to be properly retransmitted.

Both sides place transmitted frames into a queue and wait for the frame to be ACKd. If a frame is not ACKd within a set amount of time or the frame is NAKd then the entire queue starting from timed out/NAKd frame is retransmitted.
