##Flow Control

The RPC network supports queued messages. Therefore transceivers must be in an rpc_rx_ready state to receive new messages.

## RPC Packet Format

Messages are fixed 128-bit datagrams, consisting of eight 16-bit words.

Word 0: tx_dst_addrt

Word 1: NODE_ADDR

Word 2: {tx_callnum, tx_type, tx_d0[20:16]}

Word 3: tx_d0[15:0]

Word 4: tx_d1[31:16]

Word 5: tx_d1[15:0]

Word 6: tx_d2[31:16]

Word 7: tx_d2[15:0]
