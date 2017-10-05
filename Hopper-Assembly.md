# Hopper Assembly
## Printing the Bucket
* The bucket can be printed as oriented in the STL file
* This is one of the longest prints required by the feeder
* No supports are required

## Drilling Mounting Holes in the Bucket
* The bucket has a five starter holes on the inside face. M3 screws will need to pass through these, so drill them out with either a 3 mm or 7/64" drill

## Printing the Frame
* If possible, remove all supports in your slicer except:
  *  At the bottom rear where the hopper drop tube fits into a vertical slot in the frame
  *  In the cutout in the vertical tube section of the frame where the microswitch's blade will fit
  *  In the cutouts for the barrel plug and power switch
* If your slicer doesn't support custom supports, you should be OK to print without supports but you will need to do some additional finishing
<center><img src="images/framesupports.jpg"/></center><br/>

## Adding Inserts to the Frame
* Use a soldering iron to insert two brass inserts into the frame in holes indicated in the picture below 
* The inserts should go in with the split end first
* Hold the insert with a pair of kneedle-nosed pliers and place the tip of the soldering iron in the threaded open end of the insert, applying firm pressure until it sinks into the plastic

<center><img src="images/frameinserts.jpg"/></center><br/>

## Printing the Sensor Extenders and Prepping the Microswitch
* The microswitch I spec in the parts list is very sensitive, so it can be activated by the weight of a single 9mm case. However, the blade has a big square surface on the end that must be removed.
* Cut the blade just where it flares out into the big square. It will probably be a bit thick and tough to cut with tin-snips, so you may have to very gently use a hacksaw. You'll be left with the stub of the blade and will need to extend it with the 3D printed sensor extenders
* Print the sensor extenders as they are oriented in the STL files. These need to be glued onto the stub of blade on the microswitch.
* You'll notice that one half of the extender has a slot in it-- put the stub of the microswitch's blade into that slot, slather everything with Krazy Glue or your favourite plastic glue, then put the other side of the sensor extender on and clamp it up for an hour or so. If you do everything right, you should wind up with a mess that looks vaguely like this:

<center><img src="images/switchblade.jpg"/></center><br/>

It actually looks a lot better than this-- I used semi-clear PETG so it looks like the blade is poking through the plastic.

## Electronics Assembly
Wiring up the electronics is pretty straight forward, and just requires a bit of soldering. You will need to solder the power switch, the barrel plug, the microswitch and the motor in series such that the microswitch and the power switch can both interrupt the power from the barrel plug to the motor.

<center><img src="images/circuit.jpg"/></center><br/>

* The motor should turn clockwise when you look straight down the shaft
* You will need to pull the wires for the power switch through the cutout and solder it up on the outside. This is because the switch can only go into the cutout from outside-- it has press-fit flanges that snap into place when you push the switch into the cutout, but it'll be too big to push through from the inside of the frame
* The barrel plug can be inserted from the inside of the frame, and then secured with the little nut it should come with. You'll probably need to use some needle-nose pliers to tighten it
* Use some electrical tape to insulate everything
* **IMPORTANT**: Give a little extra length for the wires going to the motor. This is required to make it easier to mount the motor to the bucket after all the electronic components have been mounted in the frame and wired together
* If you're feeling fancy I guess you could wire everything to a terminal block, but I truly suck at electronics so I just wired everything together and jammed it into the frame and forgot about it :)
* Believe me: if I managed to wire this thing up, you can.


## Mounting the Microswitch
The microswitch must be bolted to the back wall of the frame so that it is correctly positioned to be activated when the drop tube fills up with cases.
* Position the switch so that the blade pushes through the slot cut out of the vertical funnel in the frame
  * The blade should go all the way across the vertical funnel and touch the other side. This ensures that cases can't slip by the blade without triggering the switch. To do this, you may need to angle the switch a little bit so that it's left and right sides aren't completely vertical
  * The tip of the blade should project a few mm below the bottom of the frame. You can see that in the following still frame from the overview video:

<center><img src="images/bladebottom.jpg"/></center><br/>

  * The blade should also be able to travel freely all the way to the left of the vertical funnel, as shown below in the still frame from the overview video. 

<center><img src="images/bladebottomleft.jpg"/></center><br/>

* Once the microswitch is properly positioned, use something thin and pointed to poke through the mounting holes in the switch and mark the plastic on the back wall of the feeder frame
* Using a 3 mm or 7/64" bit, drill holes in the wall of the feeder frame in the positions you marked
* Use two M3 bolts to secure the switch in the proper location. The bolts will need to be quite long-- in the overview video you can see that I didn't use bolts that were long enough and they wont up not having enough bolt on on the exterior of the frame to secure with a nut.

## Plate
* Print the plate as it's oriented in the STL file

## Spoilers
* Print 4 spoilers as they are oriented in the STL file

### Adding Spoilers to the Plate
* Rough up the bottom surface of the spoilers and give each a good clean with some Windex or rubbing alcohol, taking care to let them dry before proceeding. Then glue all four spoilers to the plate on the opposite side of the 3D printed runners. If you'r confused about the orientation, check the video linked in the overview section.
* I just use Krazy Glue for this, and put a heavy book on the plate and leave it to dry for a few hours. You can use any glue that works well to bond plastic to plastic. 

## Hub
* Print the hub as it's oriented in the STL file
* In a later step, you'll need to mount the 3D printed hub to the metal set-screw hub and attach it to the motor

## Funnel
* Print the funnel as it's oriented in the STL file. It should slot into the bottom of the frame.

## Mounting the Motor
* Using two 6-32 x 1/2" screws, attach the 3D printed hub to the metal motor hub
<center><img src="images/hub.jpg" width="300"/></center><br/>
<center><img src="images/motorhub.jpg"/></center><br/>

* Using M3 screws, mount the motor to the back face of the bucket. The shaft of the motor should pass through the hole in the center of the bucket. The holes you previously drilled in the bucket using partial guide holes should line up with holes in the top of the motor
* Using a hex key, mount the 3D printed hub and metal motor hub to the shaft the motor inside the bucket. Make sure the set screw is tight enough so that the hub is tightly connected to the shaft
* The motor should now be securely mounted to the back of the bucket, and the hubs should be on the inside of the bucket
* **IMPORTANT**: You'll be doing all this *after* the wiring is completed. Be careful not to put excessive pressure on any of the wires

## End Result
This should complete the assembly of the hopper