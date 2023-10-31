When Diagnostic Mode is enabled, the contents of the 2x16 character screen is sent over serial as the screen changes. 

# Enable Diagnostic Mode

```hex
1B 48
```

## Returns

Any updates will be sent over the serial port as text. The strings aren't terminated, so you'll need to add newlines yourself

## Example

```hex
30 39 3A 33 33 3A 35 37 00 54 53 65 74 3D 41 41 
31 31 2F 31 30 2F 32 33 2D 57 61 69 74 69 6E 67
```

```ascii
09:33:57 TSet=AA
11/10/23-Waiting
```

# Disable Diagnostic Mode

```hex
1B 49
```