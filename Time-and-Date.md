# Set the time

```hex
1B 41
HH mm SS YY MM DD
```

`HH` = Hour
`mm` = Minute
`SS` = Second
`YY` = Year
`MM` = Month
`DD` = Day

## Example

```hex
1B 41
08 00 00 17 01 01
```

Sets the time to 8:00:00am on the 1st of January, 2023

# Get the time

```hex
1B 58
```

## Returns

A string in the format `YYMMDD-HHmmSS`

`YY` = Year
`MM` = Month
`DD` = Day
`-` = Hyphen
`HH` = Hour
`mm` = Minute
`SS` = Second

## Example

```hex
3233303130312d303830313031
```

Time is 8:00:00am on the 1st of January 2023, or `230101-080000`

# Set Date Format

This affects how the date is *displayed* on the controller. You still need to send data as described in this documentation (e.g. `HHmmSSYYMMDD` for setting date / time)

## US Date format

This sets the controller to use "US" style date format, MM/DD/YYYY

```hex
1B 4A
```

## Australian / NZ Date Format

This sets the controller to use the "Australian" style format, DD/MM/YYYY

```hex
1B 4B
```

# Set Time Format

This affects how the time is *displayed* on the controller. Data is still sent to the controller in 24 hour mode regardless of format.

## 24 hour mode

```hex
1B 4C
```

## 12 hour mode

```hex
1B 4D
```