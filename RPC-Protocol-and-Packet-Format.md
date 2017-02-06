##Topology

The RPC Network is made of a quad-tree of RPCTransceiver modules. The RPC network supports blocking messages, therefore a receiver must signify that it's ready to receive another RPC message.

##Flow Control

Transmitter waits for rpc_rx_ready to be asserted

Transmitter asserts rpc_tx_en and sends the first DATA_WIDTH bits of the message

Transmitter sends remaining data, if any, on consecutive clock edges.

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
