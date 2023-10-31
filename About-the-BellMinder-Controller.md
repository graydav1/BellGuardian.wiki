The BellMinder controller is built using a custom PCB with off the shelf parts.

It has a few IO things:

* RS232 over 8P8C (i.e. the same plug type as Cat 5 cable)
* Reset button (pressable with a paperclip)
* Power jack (9v AC) barrel connector
* Relay connector (32v, 2A max), Normally opened or normally closed relays supported.
* Disable / Enable switch
* Bell momentary button
* Alt plan momentary button
* 2 line, 16 character LCD display

Some variants have an LED status light on the front right.

# Rings

A ring is a specific time to ring the bell, as well as a duration to ring the bell for. 

# RingPlans

A RingPlan is a group of individual Rings.

The controller expects 15 ring plans with 40 rings in it. See the page on sending plans to the controller for more information

# Days

The controller runs on a 32 day, 14 month plan (January 1st, to the end of February the following year). Each day can have two plans assigned to it, a main plan, and an alternate plan. You can change between main plan and alt plan by either sending the command to switch plans, or by pressing the Alt button on the controller

You can handle the 32 day months like this:
- Work out how many extra days are in each month. So for example January will have 1 extra day to bring the total days to 32. February (non leap year) will have 4 extra days to bring the total to 32, and so on.
- Add up all the extra days so far (so if your date is in March, you'll have 5 extra days -- you don't include the extra days at the end of the current month)
- Work out what day of the year you're up to normally (e.g. February 1st = Day 33), then add the extra days. For March 7th, it'll be day 71 (66 actual days, 5 extra days)