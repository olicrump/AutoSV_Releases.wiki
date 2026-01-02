# Welcome to the AutoSV_Releases wiki!

Thanks for looking into AutoSV – it’s been a passion project of mine for a few years, with an aim to save my time as an SE on site and help avoid human errors when filling out large fly sheets. There are 2 versions of the script, both originate from the same python script and have been compiled using PyInstaller.

I use a Mac primarily, so if you’re on Windows the screenshots in this wiki may look slightly different from what you get, but the functionality (and bugs) should be the same.

## The Main Window

<img width="821" height="472" alt="image" src="https://github.com/user-attachments/assets/139aefb0-76fd-417a-ab86-911ab74efe66" />

This is what you should see when you open up AutoSV. When there's no file loaded, everything apart from the `Import from File` button is disabled. To get started, let's load a file.

AutoSV will currently open `.pdf` `.dbpr` and `.dbev` files. If you select a PDF that isn't a SV report, it'll raise an error, go back to the main window and you'll need to try again. However if you select a valid file, you should see something like this:

<img width="829" height="478" alt="image" src="https://github.com/user-attachments/assets/43281e62-e580-4842-9142-8953aea0a685" />

There's a lot going on here, so let's break it down starting in the top left corner:

### Loaded File

This shows the file name of the SV project that the PDF was generated from - this is pulled from the header of the PDF - note that this is different from the file name of the PDF.

### City Name

This field is a textbox, the dropdown will show some suggested options but you can still type custom text here. This will appear in big letters at the top of all the excel sheets, and is intended to help highlight which city / show / design version this paperwork applies to. The dropdown options are made by splitting up the filename above, and by default it chooses the second 'word' as this was how I structured my filenames.

### System Engineer and Company:

These fields will be added at the top of all the excel sheets, the SE field will default to the "Author" name from the SV report if one was specified.

### Z-Axis Zero

Again this is added at the top of the sheets, intended to communicate where the "ground level" is in the design, and so where trim measurements should be taken from - I've added some common options, or you can type your own.

### Export Units

AutoSV deals with metric values internally - it'll convert from other units on import, and can convert back to imperial on export, or even show both units for those lovely trans-atlantic tours. The dropdown gives 3 options:
* **Metric (default)** - Meters.Centimeters and weight in kg
* **Imperial** - Feet & inches.decimal inches and weight in pounds
* **Both** - Splits all relevant cells down the middle and shows both values

### Filter Sources

AutoSV does not need to export every single source in your project, often systems are symmetrical or not all flown at once, so it's possible to select only the sources you need at a given time.

This box allows the user to pre-select a sub-section of the sources in a file based on their position or configuration:
* **Only Flown & X-Pos (default)** - All flown sources that have a positive (or zero) X-position (typically the left side of the system)
* **All Sources** - Selects everything
* **Only Flown** - Selects all "flown" sources
* **None** - Selects nothing

The selection can be manually adjusted at any time using the tickboxes on the right hand side - this is just intended as a starting point.

### Source List (right-hand side)

This shows a scrollable list of all the sources in the imported project, with a checkbox next to each one allowing you to choose which sources you do and don't want to export to the excel sheet.

### Export Selected Sources

This will ask you where you want the exported file to go, and will assume the same location as the imported file, with the same name plus "_AutoSV" added to the end. You can of course move/change this as you wish.

Once exported, it'll confirm and then ask you if you'd like to open the spreadsheet so you can edit/print/screenshot it quickly.


