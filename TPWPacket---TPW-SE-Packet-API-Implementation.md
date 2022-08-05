### Packets
Packets are how the game and server talk to one another. TPW-SE is based on a TCP server using the Windows Sockets API for C#.
Packets are created programatically using the TPWPacket API included in TPWSE.Common assembly. Use this functionality for creating
well-formed packets programatically. Trying to create them by-hand can be time-consuming and create errors.

Packets are generally non-human readable.