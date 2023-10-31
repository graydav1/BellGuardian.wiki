The software communicates with the controller via RS232 at 4800 baud.

Each command starts off with `1B`, followed by another byte which indicates the command.

You need to send `1B` and the command byte as one packet, then the additional data as another packet. If you send it all as one packet, the controller will ignore it. 