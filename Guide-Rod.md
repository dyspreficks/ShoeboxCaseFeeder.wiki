# Making the Guide Rod
The guide rod passes through the lower shuttle and forces it to move back and forth as the press ram rises and falls. Maing it is probably the trickiest part of the build.

**Note**: as of 2017/09/28 I think you can get away with section A being as short as 50 mm, with 30 mm of that length being threaded. I have updated the diagram in this section and the STL template, but the picture of the guide rod that I created for myself in my initial version still shows a much longer section A with much more of it threaded.

To make the guide rod, you need to bend a brass rod into a particular shape and then thread it at both ends. Maybe you have a fancy device to help you bend pipes and rods, but I had to do it by hand. I actually experimented with a number of 3D printed jigs and guides, and even bought a commercial wire bending tool-- but in the end I wound up just sticking the rod in a vice and bending it by hand.

I'll describe the guide rod that I made as best I can here, and there are STLs to help you match yours to mine.

## Basic Info
* The rod is made from 3/16" brass stock. You can probably pick this up from Home Depot or a similar store. I chose brass because it's easily strong enough for this purpose, and is a lot easier to work with than steel or aluminum.
* The finished guide rod measures approximately 230 mm in height x 55 mm in width
* The rod is bent into four sections (labeled in the diagram below)
  * A should be vertical, and is threaded. This section is bolted into a hole in a plate attached to the press with two bolts.
  * B is sharply angled, and forces the lower shuttle to quickly move away from the shell plate while the ram is rising to allow it to rotate. This is necessary because the arms of the pusher actually project into the shell plate when the press ram is in the bottom position
  * C is angled more modestly, and forces the shuttle to move back to pick up a new case while the press ram is rising, and down to push the case into the shell plate while the ram is falling
  * D should be more or less vertical, and is threaded. It passes through the upper platform and is held in place by a nut. It anchors one end of the spring for the upper shuttle.
* The top and bottom of the rod are threaded for 10-32 nuts
  * The top of the rod has a threaded section 20 mm in length
  * The bottom of the rod has a threaded section 30 mm in length

<img src="images/guiderod.jpg"/><img src="images\guideroddimensions.jpg"/>

## Bending the Guide Rod
There isn't too much technical detail that can be added here beyond simply stating that you need to bend a 3/16" brass rod into a shape that more or less matches the dimensions described in this section. But here are a couple of tips:
* The STLs include two 3D printable mock-ups of the guide rod that you can print and use as a model. There is a full-sized version that matches the target dimensions of the guide rod, and a smaller one with shortened sections A and D to fit into smaller print volumes.
* If you have a wire bending tool, you probably won't have much of a problem bending the rod into the proper dimensions. But I had a lot of trouble finding a cheap tool that could handle the small diameter of the 3/16" rod
* You can do a fairly good job just by putting the rod in a vise
* If you don't have a vise available, you can actually get fairly good results just by drilling a 1/4" hole in a thick piece of wood and clamping it to a desk, inserting the rod and using the edges of the hole to bend it
* If you're free-handing it, you might wind up warping the guide rod. If found that camping it tight in a vise and leaving it overnight straigtened out any remaining warp that I couldn't fix by hand

## Threading the Guide Rod
Unfortunately, the guide rod does need to be threaded at both ends. I experimented with various designs that used a 3D printed rod, but nothing really worked very well. I'm still looking into making that work.
* You'll need a standard tap and wrench kit with a 10-32 tapping die. 
* Bend the rod first, and then thread it on both ends
* Use a file to round off the edges of the flat end of the rod before you try to start threading. This will make it much easier to get the die onto the rod.
* Use a bit of oil to make the process easier. This is particularly helpful when backing the die out after the threading is finished
* Use a vice to hold the rod while you work on it
* Leave as little of possible of the rod outside of the vice while you're cutting the threads. This will help keep warping to a minimum
* Add threads to about 25 mm of section D and about 55 mm of section A. (Or, if you used a slightly shorter section A, add threads to about where you can see them end in the picture above).

## STLs
The kit includes an STL called *Ideal guide rod.stl*. Print this in the orientation found in the file and use it to make sure the dimensions of your guide rod are correct. (I actually experimented with a 3D printed guide rod using this model, but it flexed too much to be useful).

<img src="images\printedguiderod.jpg"/>
