# Getting started

## The Student Hilite Version 

You may are sitting in front of the the Student Hilite version and you will not see the underlying complexity of the Simulation technology. That's on purpose, because we want to give you the chance to use a quite sophisticated technology without a steep learning path:  ***It's just your geometry and the combination of colors and light***

This help pages want to give you an impression of how to use the Hilite Viewer and what to expect from the Hilite technology ..we just call it hilite, because it just a fine word for this gem.

### What is Hilite and what is the Hilite Viewer?

Hilite started in early 2010 as a research project from VrVis with two industry partners. Zumtobel lighting and Hefel wohnbau.

The goal was to find out if a gpu can be used for light simulations tasks in realistic sized projects/geometries and updates changes in the geometry and in lighting interactively without any break.  
At that time the only way to get valid simulations results was to use cpu based raytracing or radiosity and the challange was to prove that a new technology called virtual point lights together with shadowmapping can give also valid results.

#### The Hilite simluation technology 

The shadow mapping methode should be used for the direct light part (like a beamer) and the virtual point lights should do the indirect part.  
The special twist was the way the hilite terchnology tried to reducing the amount of calculation by using less photons for NOT getting a pixel value, but a weighted area of light energy on the wall. If you know the size of the area on a wall with a given amount of lightenergy, you can then -again- emit this amount of light as one single virtual pointlight.

Starting with very easy geometries it was clear that this simulation technology can be challenged with more complex geometries like this...   
[![image.png](http://dyn.cgtechniques.com:2665/uploads/images/gallery/2024-11/scaled-1680-/image.png)](http://dyn.cgtechniques.com:2665/uploads/images/gallery/2024-11/image.png)

.. but it also required a kind of userinterface for testing what happend if you change the position of a geometry or the direction of a light.

#### The hilite viewer

To test the ability of interactively updating the position of geometry or even changing the properties of the lights, a basic user interface was created. It was a basic viewer with some tools like picking things and navigating trough the scenes

Never the less the used scenes got more and more complex and there was at least a demand of getting a better overview of what hilite was loading. The scene tree got a panel to unveil the structure of a loaded geometry and an additional light panel filtered out only the lights and gave the ability to change intensity and lightcolors.

In late 2012 a material editor was added, and able to change so many parameters, that the first real project was challenging the technology.  
This showed the huge potential of the technology not only about lighting but also to communicate interior designs and make quick deceptions in collaboration with all involved partners in an architectural project- the hilite technology and the hilite viewer was just so fast that in one meeting the whole architectural project evolved to a lovechild of project owners, architects and lighting designers.

The research in CG technology is never linear and in the case of the Hilite simulation technology we were facing some problems because we were looking in so many directions to solve a single research topic, but the hilite viewer mostly stays the same and evolved int o a quite complex tool to operate a complex technology.
