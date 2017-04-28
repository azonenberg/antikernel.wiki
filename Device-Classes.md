Each device may support one or more standard device interfaces, plus custom commands.

# Interface types

* [[BlockDevice]]
* [[CharacterDevice]]
* [[ResourceManager]]

## ResourceManager

Any node that creates handles must implement this interface. A node may support multiple types of handle, identified by a type. Type zero must always be implemented, others are optional.

### RMGR_ALLOCATE (RPC call 0x00)

Allocates a new resource.

Call:
* d0: Handle type.
* d1/d2: Not specified by this class. Implementation-defined hints/flags are allowed, but zero must be a valid value.

Return success:
* d1: Resource handle
* d0/d2: Not specified by this class. Implementation-defined metadata is allowed.

Return fail:
* All fields not specified. Implementation-defined metadata is allowed.

### RMGR_FREE (RPC call 0x01)

Frees a resource. The resource must be reset to a deterministic state (ex: all zeroes for a RAM page, or all ones for a flash page) before it is RMGR_ALLOC'd to another node, however the exact timing of this wipe is implementation defined; the wipe need not occur before RMGR_FREE returns as long as it is guaranteed to complete before RMGR_ALLOC returns the same handle to another node.

Call:
* d0: Handle type
* d1: Handle to free
* d2: Not specified by this class. Nodes may accept hints in these fields, but zero must be a valid value.

Return success:
* All fields not specified. Implementation-defined metadata is allowed.

Return fail:
* All fields not specified. Implementation-defined metadata is allowed.

### RMGR_CHOWN (RPC call 0x02)

Transfers ownership of the resource to another node. The caller loses all rights to the resource.

Call:
* d0: Handle type
* d1: Handle to free
* d2: 16-bit ID of the resource's new owner. The high 16 bits are implementation defined, but zero must be a valid value.

Return success:
* All fields not specified. Implementation-defined metadata is allowed.

Return fail:
* All fields not specified. Implementation-defined metadata is allowed.

### RMGR_PURGE (RPC call 0x03)

Frees all resources of the given type owned by the caller. The net effect is equivalent to calling RMGR_FREE on each open handle in an implementation-defined order.

Call:
* d0: Handle type
* d1/2: Implementation defined, zero must be legal

Return success:
* All fields not specified. Implementation-defined metadata is allowed.

Return fail:
* All fields not specified. Implementation-defined metadata is allowed.