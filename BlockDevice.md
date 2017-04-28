# BlockDevice device class

A BlockDevice is a node which stores data in fixed-size chunks. Nodes must read/write one or more chunks with each transaction.

Not all block devices support both reading and writing, for example a ROM is a read-only block device.

Many (but not necessarily all) BlockDevice nodes implement the [[ResourceManager]] interface.

## BLOCKDEV_GETINFO (RPC call 0x04)

Gets information about a block device.

Call:
* All fields not specified. Implementation-defined values are allowed for querying additional properties of the device, however 0x00 must return the base metadata described below.

Return success:
* d0[17]: TRUE if the device is readable
* d0[16]: TRUE if the device is writable
* d0[15:0]: Block size, in 32-bit words. This value is always between 1 (4 bytes) and 512 (2 KB).
* d1/d2: Not specified. Implementation-defined metadata is allowed.

Return fail:
* All fields not specified. Implementation-defined metadata is allowed.

## DMA read:

Reads data from the device, if supported.

The read address must be aligned to the block size. The read length must be an integer multiple of the block size; nodes must properly handle multi-block reads (up to a maximum of the DMA network MTU) even if this means performing multiple consecutive operations at the physical layer.

## DMA write:

Writes data to the device, if supported.

The write address must be aligned to the block size. The write length must be an integer multiple of the block size; nodes must properly handle multi-block write (up to a maximum of the DMA network MTU) even if this means performing multiple consecutive operations at the physical layer.

Note that some block devices may require an erase operation or similar preparatory command to write to a non-blank location.