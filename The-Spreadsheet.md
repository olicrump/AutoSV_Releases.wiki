AutoSV uses a python package called XlsxWriter to organise all the data pulled from your project into a few different worksheets. The main even is of course the fly sheet:

# The Fly Sheet

<img width="665" height="638" alt="image" src="https://github.com/user-attachments/assets/f83543ba-9f58-46a5-a2da-5cdf16f29c4f" />

This is the raw output that AutoSV will write straight from a file - it's designed to be compact but readable, giving the end user all the information they need to fly the system.

## Group and Array Names

The array name is the name that you defined in the file, the group is a little less simple - if you've structured your file well it should work fine, but it will tie each source back to the last group header that it read from the PDF, so if something isn't in a specific group it may show the last registered group name instead of that source's direct parent. Confusing, but not the end of the world - I've not worked out a sensible way to solve this yet.

In the case of d&b files, the group name is filled from the product type (GSL, SL-SUB, V-Series...)

## Masses

Pretty self explanatory, pulls values directly from the file and converts them if required - all values with a unit are stored as a number with appropriate formatting baked in.

## Heights, Sites, Azimuth

Shows the top and bottom heights of each array, the top and bottom site, and Azimuth. The bottom height and top site are highlighted in yellow for readability.

## Frame Config

Shows the Bumper name and pickup points for each source. If the bumper is inverted (forward extension) the top cell will format as red with white text, and similarly if a pullback is in use the bottom cell will change colour to yellow.

With d&b files, this will also show tension / compression mode, with the single pick location or grab link position respectively.

## Angles

Underneath you'll get a cell for each enclosure (or panflex element, in the case of L2) with it's angle and a space for the annotating how it's connected (there's some pre formatted cells in the "cabling" sheet that you can paste in)

If applicable, the cabinet name will have any panflex setting added on according to it's position:
* **[110] or [70]** - Symmetric settings are shown like this regardless of position, [70] is formatted with a green background for readbility
* **[90 Off]** - For an end on show facing in the default direction, this would indicate coverage steered _Offstage_, so the _onstage_ panflex fin needs to be pulled out
* **[90 On]** - For an end on show facing in the default direction, this would indicate coverage steered _Onstage_, so the _offstage_ panflex fin needs to be pulled out

Of course if a source is in the middle of the room, this logic falls apart, so in this case:

* **[90 SL]** - This would indicate coverage steered towards _stage left (house right)_, so the _stage right (house left)_ panflex fin needs to be pulled out
* **[90 SR]** - This would indicate coverage steered towards _stage right (house left)_, so the _stage left (house rightt)_ panflex fin needs to be pulled out

All this was developed to work well on "normal" arena tours, so I appreciate there's some room for interpretation here on more complex shows - if you're in any doubt please make sure you verify the output before flying the system.

With SL-Series systems in compression, the angle cell will also show either a `[c]` or `[t]` to indicate the compression status of that box

## Warnings

Soundvision warnings are processed and appended underneath each hang on this page.






