This page describes how to manually ring the bell, either continuously, for PTI, or for CrazyMan.

# Stop Ringing

This command stops the bell from ringing, regardless of if it's a PTI, CrazyMan or "always on" ring

```hex
1B 44
```

# Set Special Ring Times

This command will set the special rings times on the controller so that when you send a command to start ringing the bell, it'll use these durations.

```hex
1B 55 05 02 5A 02 02 - 1 byte PTI Ring Duration, 2 bytes of PTI pause duration, 1 byte of CrazyMan ring duration, 1 byte of CrazyMan ring pause
```

In the example above, when in PTI mode, the bell will ring for 5 seconds then pause for 10 minutes (`02 5A` = 602 seconds). In CrazyMan mode, it'll ring for 2 seconds, then pause for 2 seconds. 

NOTE: When sending a plan to the controller, the ID byte is `1B 45`, but when using the ring menu in the BellMinder software, it's sent as `1B 55`. I don't know what the difference is between the two, except perhaps as a way to distinguish internally if the special ring times were set as a result of sending the plan, or as a result of manually starting the rings from the menu.

# Continuous Ring

This will open the relay and ring the bell until you tell it to stop

```hex
1B 43
```

You might also be able to use the following, but this hasn't been tested:

```hex
1B 55 01
```

# CrazyMan Ring

CrazyMan Ring is an emergency ring that will ring for a duration, then pause for a second duration, then repeat until you send the stop ring command

```hex
1B 55 03 - Start the ring (CrazyMan ring)
```

# PTI Ring

PTI Ring is for Parent Teacher Interviews. It's exactly the same as CrazyMan, but allows for longer durations between rings (e.g. greater than 255 seconds / 4 minutes)

```hex
1B 55 02 - Start the ring (PTI ring)
```