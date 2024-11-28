# Basics for using any 3d tools

## Understanding these strange numbers in the world of 3D 


### The coordinate system

#### Overview and Position

A coordinate helps placing and manipulating (move/rotate/scale) geometry and sets the scale.  
Without this it's impossible to collaborate with other tools or artists.

It's basically uses **<span style="color: rgb(224, 62, 45);">X</span> <span style="color: rgb(22, 145, 121);">Y</span> <span style="color: rgb(53, 152, 219);">Z</span> axis** to describe the position of a geometry (object).With that it's possible to move things a given value in one or more directions.

##### Units

The coordinate sysrtem is also using something like a system unit and a display unit. Most likeley the system unit is meter but tools from the states like sketchup or 3dsmax are using inch.  
Nevermind - they display meter .. so you can use them anyway - BUT keep in mind that whenever you collaborate with a different software you may have to convert the systemunits to meter during importing or opening the file.

##### The direction of XYZ

The direction is somehow relative since we haven't defined how we interpret the **<span style="color: rgb(224, 62, 45);">X</span> <span style="color: rgb(45, 194, 107);">Y</span> or <span style="color: rgb(53, 152, 219);">Z</span>** axis in a virtual room.

Think about a sheet of paper in portrait: the longer side will represent the Y Axis, the shorter side the X Axis and the z would be the up direction- like placing a pencil perpendicular to the sheet of paper. .. but as usual there are more then one way to define it. ..so it depends to the software, but hilite can convert virtually all of these variants

There is a bridge to remember the direction: X = -&gt; &lt;- ..like horizontal ..so Y is kind of V the down direction ..vertical ..right?  
And then there is the color scheme <span style="color: rgb(224, 62, 45);">X = RED</span> , <span style="color: rgb(22, 145, 121);"><span style="color: rgb(45, 194, 107);">Y = GREEN</span> </span> and <span style="color: rgb(53, 152, 219);">Z is BLUE </span>..coming from graphics where a commonly used color system is RGB = XYZ

##### The origin of a coordinate system

The origin of the coordinate system could be the center of the sheet of paper or the lower left corner - in 3D tools it's given by individual definition, but whenever you are opening or importing geometry it can be anywhere because there is no lack of real estate in a irtual enviroment with plus and minus values in all directions

<p class="callout warning">Anyway: you want to place geometries close to the origin and have coordinate values closer to the \[0m/0m/0m\] coordinate since computergraphics can't scale the preceicion lineary and a value of \[123.12m/543.12m/0.00m\] is better to handle like \[33343534545452.12m/3434354454654456523432.45m/0.00m\] ..right?</p>


#### Rotations

the thing with rotations is difficult, since we are talking about a value for rotating something not only around one , but freely around three axis which has to be reliable to the coordinate system .. and then we don't even know how to define a value for the full rotation: 100% , 360° , 1rad, 3.14..

Well in hilite a full rotation is 360° and you can rotate around all XYZ axis in the local and global coordinate system.

##### Understanding the destruction of a defined rotation in the global coordinate system

Think about an airplane. it can rotate up and down - let's asume this is the Y axis ..fine!  
It can fly to the left and to the right .. say by rotationg the Z axis.  
And since it's cool it can roll to the side.. we have the X axis

- So you start and rotate the plane in Y axis to gain height and then return to the 0 value to fly straight - cool is working
- Now we are heading to our destination and rotate Z to the left side ..and ..and then? .. you can't go back to 0 since you would not arrive our destination.
- We keep the z rotation. The coordinate system stays the same.
- Later you want to land the plane and set the Y axis to fly down to the airport.. but if you do this with the given coordinate system the airplane also starts to roll over the X axis since the Z axis just do this extra mess with the rotation on all three axises - no chance to controll it with the global coordinates.

##### The Object coordinate system 

We have only full controll if we rotate the airplane with the coordinate system it had by it own when it was imported. This is the Object coordinate system.

Now we are rotation a geometry by it's own coodrinate ssystem, which never changes and which can always set back to 0,0,0 to be aligned to the