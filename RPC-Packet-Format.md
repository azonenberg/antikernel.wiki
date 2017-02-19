RPC Packets are fixed 128-bit datagrams, consisting of eight 16-bit words. RPC Packets are sent and received by RPCTransceivers. Packets currently support up to 6 arbitrary 16 bit words, with one word sent per clock cycle.

Word 0: tx_dst_addr - The 16 bit address of the destination 

Word 1: NODE_ADDR - The 16 bit source address 

Word 2: {tx_callnum, tx_type, tx_d0[20:16]} - Can be an RPC Call, A TX Type or the first of 6 arbitrary words

Word 3: tx_d0[15:0] 

Word 4: tx_d1[31:16]

Word 5: tx_d1[15:0]

Word 6: tx_d2[31:16]

Word 7: tx_d2[15:0]

# RPC Transceivers 

RPC Transceivers support blocking operations and must therefore signify a "ready" state before being able to receiver further messages. To do this, the transmitting RPCTransceiver waits for rpc_rx_ready to be asserted by the receiver. The transmitter then assertts rpc_tx_en and sends the first DATA_WIDTH(specified by SoC designer) bits of the message. The transmitter must then send the rest of the packet on the consecutive clock cycles.

## Transmission

Transmitting packets requires the sender to follow a specific order of events.

Load rpc_fab_tx_* with the message to be sent

Assert rpc_fab_tx_en for one cycleAG debug tunnel provides a bridge from PC-based test code to IP running on an Antikernel SoC.

rpc_fab_tx_done goes high combinatorially for one cycle as the last word of the message is sent.

Do not change rpc_fab_tx_* until rpc_fab_tx_done goes low.

rpc_fab_tx_busy is high during the entire period of a send, including the "wait for rx_ready" phase.

Note that if DATA_WIDTH=128 and rpc_tx_ready is set, rpc_fab_tx_done will be asserted combinatorially.

## Receiving Messages 

Assert rpc_fab_rx_ready for one cycle
Wait for rpc_fab_rx_en to go high and process rpc_fab_rx_*
If still ready to receive another message, keep rpc_fab_rx_ready high.
Note that two messages can arrive on consecutive clocks if DATA_WIDTH=128 and rpc_fab_rx_ready is held high,
so any node doing this must have a 2+ message receive FIFO.


