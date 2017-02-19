##Network Topology

Antikernel nodes communicate through a [Network-On-A-Chip](https://en.wikipedia.org/wiki/Network_on_a_chip). Antikernel's NoC topology is a [quad-tree](https://en.wikipedia.org/wiki/Quadtree) of RPC routers that manager communication between nodes.


##Flow Control

RPCTransceiver modules support blocking - they must be in a "ready" state 

RPCTransceiver modules support blocking and therefore must be in a ready state to receive new messages.

Transmitter waits for rpc_rx_ready to be asserted

Transmitter asserts rpc_tx_en and sends the first DATA_WIDTH bits of the message

Transmitter sends remaining data, if any, on consecutive clock edges.

## Transmission

Load rpc_fab_tx_* with the message to be sent

Assert rpc_fab_tx_en for one cycleAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.

ROUGH DRAFT OF THE PROTOCOL, UNFINISHED
Fra

rpc_fab_tx_done goes high combinatorially for one cycle as the last word of the message is sent.

Do not change rpc_fab_tx_* until rpc_fab_tx_done goes low.

rpc_fab_tx_busy is high during the entire period of a send, including the "wait for rx_ready" phase.

Note that if DATA_WIDTH=128 and rpc_tx_ready is set, rpc_fab_tx_done will be asserted combinatorially.


## RPC Packet Format

Messages are fixed 128-bit datagrams, consisting of eight 16-bit words.

Word 0: tx_dst_addr

Word 1: NODE_ADDR

Word 2: {tx_callnum, tx_type, tx_d0[20:16]}

Word 3: tx_d0[15:0]

Word 4: tx_d1[31:16]

Word 5: tx_d1[15:0]

Word 6: tx_d2[31:16]

Word 7: tx_d2[15:0]
