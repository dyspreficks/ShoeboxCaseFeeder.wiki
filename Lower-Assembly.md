# Lower Assembly

## Printing the Shuttle
The lower shuttle is probably the trickiest part in the feeder to print and finish. It needs to be dimensionally accurate with fairly close tolerances so that it can smoothly slide back and forth on the metal arm that sticks out from the press ram without too much slack. This means you will have to do a bit of work with a pick or other sharp object to remove supports in some tricky places.

Print the shuttle in the orientation found in the STL (upside down). It might be tempting to stand it on its end, which would drastically remove the amount of support material required and the difficulty in removing it. However, I've found that printing the shuttle on its end makes it very difficult to get the inside surfaces smooth enough, because then the layer lines will run at right angles to the axis in which the shuttle has to move back and forth along the metal arm on the ram.

I use Simplify3D for printing and I've found its support generation extremely useful in this particular case, because with a little effort you can remove the supports from the inside of the shuttle in big chunks.

<center><img src="images/shuttlesupports.jpg"/></center><br/>

### Finishing the Shuttle
* Remove supports. Removing the supports on the internal surfaces will be a bit tricky. I use a long pointy pick or scribe, and work my way in torward the center from both ends. I try to remove the base of the support so that I can try to peel it all away as a single unbroken strip.
  * **IMPORTANT**: You need to remove *all* of the supports, including any left-over material. if the supports aren't entirely removed, the shuttle will bind up when you try to place it on the press.
* Smooth the inside surfaces. The shuttle runs back and forth along a metal arm that emerges from the press ram, so the inside surfaces need to be reasonably smooth and free of obstructions. I use a file that fits into the space between the shuttle 'arms' and then repeatedly move the shuttle back and forth along the length of the file, making sure I get all of the surfaces.
* Size the shuttle. The shuttle should move freely back and forth along the metal arm on the press without too much wobble. In some cases, depending on your printer settings, you might wind up with a print that doesn't actually fit on the press or is too tight. You may need to use a file to reduce the inside surfaces a bit. A long, flat file can be used for this-- it's best to slide the shuttle back and forth along the file rather than the other way around. 

<center><img src="images/shuttlesmoothing.jpg"/></center><br/>

## Printing the Sail
* Both the top and bottom sail parts can be printed in the orientation found in the STL files

### Finishing the Upper Sail
* For best results, smooth the top surface of the sail top as shown in the picture below:

<center><img src="images/sailsmooth.jpg"/></center><br/>


## Printing the Pusher
* Print the pusher in the orientation found in the STL file

## Add Threaded Insert to Shuttle
* Add a brass threaded insert to the hole in the shuttle
* Use a soldering iron to heat up the inserts and push it in split-end first
* Hold the insert with a pair of kneedle-nosed pliers and place the tip of the soldering iron in the threaded open end of the insert, applying firm pressure until it sinks into the plastic

<center><img src="images/shuttleinsert.jpg"/></center><br/>

## Final Result
When all steps are completed, you should have everything you need to for the lower assembly. In a later step, you will mount the sail and pusher, and place the shuttle on the press.