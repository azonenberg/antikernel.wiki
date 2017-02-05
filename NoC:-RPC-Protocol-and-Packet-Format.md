##Flow Control

The RPC network supports queued messages. Therefore transceivers must be in an rpc_rx_ready state to receive new messages.

## RPC Packet Format

Messages are fixed 128-bit datagrams, consisting of eight 16-bit words.

Word 0: tx_dst_addrt - The destination Address

Word 1: NODE_ADDR