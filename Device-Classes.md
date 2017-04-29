# Device Interfaces

NOTE: As of now, none of this stuff is actually implemented. Suggest changes while you can!

Each node may support zero or more standard device interfaces, plus optional implementation-defined commands.

Creators of interface specifications should take care to avoid opcode collisions with other interfaces that are likely to co-exist within the same node.

TODO: Talk about discovery stuff

* [[BlockDevice]]
* [[CharacterDevice]]
* [[ResourceManager]]
* [[StreamDevice]]

# Device Classes

A device class is a collection of one or more interfaces. A node may implement at most one device class plus optional implementation-defined commands.

TODO: talk about discovery stuff

* [[MemoryController]]