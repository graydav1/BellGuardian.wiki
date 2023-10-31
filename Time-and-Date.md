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