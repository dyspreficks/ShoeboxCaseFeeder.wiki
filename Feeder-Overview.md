# Overview
This page describes the various parts of the case feeder and their function. However, if you really want to get an idea of how the thing works, go watch this short but annoyingly detailed [video](http://youtube.com/myvideo) I put together.

# Assemblies
The case feeder is broken down into several assemblies:
* Hopper - holds cases and properly orients them
* Drop tube and support - drops cases from the hopper down to the upper
* Upper - moves properly oriented cases from the drop tube to the lower
* Lower - pushes cases into the shell plate
* Miscellaneous - various supporting hardware

# Hopper
The hopper consists of the following 3D printed components:
* Bucket - holds unsorted cases
* Plate - caliber-specific rotating disc that sorts cases
* Hub - attached to the electric motor to drive the rotating plate
* Hopper funnel - feeds sorted cases into the drop tube
* Frame - holds the rest of the components and the electronics

In addition, there are some non-printed parts:
* Sensor switch to cut power when the drop tube is full
* Power switch
* Barrel plug to accept power from the power supply
* Electric motor to drive the rotating plate
* Electric motor hub to connect the 3D printed hub to the electric motor
* Brass inserts and screws to attach the frame to the support column

# Drop tube and supports
The drop tube and supports consist of the following 3D printed components:
* Bracket(s) - holds the drop tube in place. You can print two of these, but you can probably get by with one
* Drop tube adaptor - reliably places cases from the drop tube into the proper location on the upper platform

The drop tube itself is just a copper pipe of an appropriate size. See the [parts list](https://github.com/dyspreficks/ShoeboxCaseFeeder/wiki/Parts-List) for deatils.

# Upper
The upper consists of the following 3D printed components:
* Upper shuttle - slides back and forth to move cases from the drop tube over to the funnel that drops them onto the shell plate
* Roller - sits at the back of the upper shuttle to allow the sail on the lower to push the shuttle forward as the press ram rises
* Platform - supports the upper shuttle and funnel. Has runners that the shuttle can slide back and forth on.
* Upper funnel - guides the cases onto a specific spot on the press ram

The main non-3D printed component in the upper is a spring that attached to the brass guide rod. The spring makes sure that the upper shuttle retracts back to its original position when the press handle is raised and the press ram descends. The spring is attached to the top of the brass guide rod as it passes through a hole drilled in the platform.

# Lower
The lower consists of the following 3D printed components:
* Lower shuttle - moves back and forth to take a case from where it falls through the upper funnel and push it into the press shell plate
* Sail upper and lower - attaches to the lower shuttle and can be adjusted to make sure that it makes contact with the upper shuttle as it rises, and pushes the upper shuttle forward. This is printed in two pieces to allow a certain amount of adjustment.
* Pusher - attaches to the front of the lower shuttle to grab a case after it falls through the upper funnel and guide it to exactly where it needs to be in the shell plate

# Miscellaneous
In addition to the non-3D printed components described above, there are a few critical pieces of hardware that can't be printed:
* The support tube - this is just a square aluminum pipe that bolts to the back of the press. It supports the weight of all of the assemblies and aligns them correctly. You'll need to drill two holes into it so that it can be bolted to the appropriate bolt holes on the press
* The guide rod - this is probably the trickiest part of the feeder to make. It's a thin brass rod that must be bent into a particular shape and threaded on both ends. I tried to find a way to 3D print this, and am still experimenting with it, but it's very tricky and the print proved impossible to add threading to without breaking. In a future design revision, I may figure out a way to attach it to the rest of the assemblies in a non-permanent fashion that doesn't require it to be threaded.
