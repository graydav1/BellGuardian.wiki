The BellMinder software was written by TechEnz and was created around 2005, making it nearly 20 years old at the time of writing.

# Running it on a modern OS

To run BellMinder on a modern OS, you need to download a few OCX files. Microsoft offers the files here: [Common Controls](https://www.microsoft.com/en-us/download/details.aspx?id=10019) but you might need to download them from a different site if it doesn't contain the files you need. Be careful when downloading from a third party site, as the OCX files may contain viruses

The OCX files you need include:

```
comdlg32.ocx
mscomctl.ocx
mscomm32.ocx
msflxgrd.ocx
```

And possibly some others. Place these in the BellMinder folder next to `Minder.exe` and see if it runs. If it doesn't, try a combination of the following:

 * Place the OCX files in `c:\windows\system32`
 * Run `Minder.exe` in compatibility mode for Windows XP
 * Run the app as an administrator

# Creating a schedule

## Using the calendar

Creating a schedule is straightforward. In the app you have two sections, a calendar on top, and a section below to let you set ring times and create ring plans.

All you need to do is click on a ring plan (one of the coloured items in the listbox in the bottom left) and then click and / or drag across the dates that you want that ringplan to be active on. You can click on a column or row header to set all the dates for that period to a particular ring time (e.g. if you click the header for the `Oct 2023` row, it'll use that ring plan for every day in that particular month. If you click on the header for the "Monday" column, it'll use that ring plan for every Tuesday in the plan)

## Creating ring plans

You can use one of 16 different ring plans in a schedule. There's 1 "No Time Set" (i.e. nothing will ring on that day) plan, and 15 regular ring plans.

To create a ring plan, just pick one of the existing ring plans (e.g. Time Set A), then on the bottom right-hand side, enter in your times. If you enter in 24 hour times for HH, it'll convert them to 12 hour. You can use the buttons in the bottom-middle of the window to edit the name and set a custom colour to make it more distinguishable. 

# Settings

If you go to Tools > Settings, you can set options in the app. The most important thing is the COM port. If not set correctly, you obviously won't be able to do anything with the BellMinder controller