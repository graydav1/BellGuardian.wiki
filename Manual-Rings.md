This page describes how to manually ring the bell, either continuously, for PTI, or for CrazyMan.

# Stop Ringing

This command is shared between all ring types.

```hex
1B 44
```

# Set Manual Ring Times

This command will set the manual ring times on the controller. It's shared between all ring types

```hex
1B 55 05 02 5A 02 02 - 1 byte PTI Ring Duration, 2 bytes of PTI pause, 1 byte of CrazyMan ring duration, 1 byte of CrazyMan ring pause
```

NOTE: When sending the plan to the controller, you the ID byte is `1B 45`, but when manually triggering the ring times, it's `1B 55`. I don't know what the difference is.

# Continuous Ring

This will open the relay and ring the bell until you tell it to stop

```hex
1B 43
```

# CrazyMan Ring

CrazyMan Ring is an emergency ring that will ring for a duration, then pause for a second duration, then repeat until you send the stop ring command

```hex
1B 55 03 - Start the ring (CrazyMan ring)
```

# PTI Ring

PTI Ring is for Parent Teacher Interviews. It's exactly the same as CrazyMan, but allows for longer durations between rings.

```hex
1B 55 02 - Start the ring (PTI ring)
```