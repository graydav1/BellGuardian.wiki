PTI and CrazyMan Ring are two special ring types supported by BellMinder

On the controller, you can hold down the Bell button, then press Alt to bring up the alert options

# PTI

Stands for Parent Teacher Interview. The bell will ring for a set duration, then pause for a duration, then ring again, repeating until you stop it.

**NOTE:** Sending this to the controller will not make it ring immediately. You still need to set the controller to use the ring type you want by either holding down the Bell button and pressing the Alt button, or by sending the necessary bytes to the controller.

# CrazyMan Ring

This is an emergency ring that operates similarly to the PTI ring, but for much shorter durations. It will ring the bell for a set duration, then pause for a duration, then ring again, repeating until you stop it. The PTI ring supports hours, minutes and seconds for the pause, whereas CrazyMan supports seconds only.

# Setting the PTI and CrazyMan Rings

```hex
1B 45
AA BB BB CC DD
```

`AA` = How long to ring the PTI bell for
`BB BB` = How long to wait between PTI rings, divided by 60
`CC` = How long to ring the CrazyMan bell for
`DD` = How long to wait between CrazyMan rings

## Example

```hex
1B 45
05 02 5A 02 02
```

This will set PTI to ring for 5 seconds, then pause for 10 minutes. It will also set CrazyMan to ring for 2 seconds, then pause for 2 seconds.