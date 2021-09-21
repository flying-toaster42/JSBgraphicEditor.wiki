_This page corresponds to v0.1.0-alpha (first public release)_

# How to use

As this is an alpha release be careful to backup your files and report any bugs on the project.

Launch application
Open an XML JSB configuration file
You should have a list of all curves (lower left pane)  

The individual control points of the curve can be manipulated through:
- Direct manipulation of the curve
- Table input (right pane)

Operations that can be invoked : 
- removal of a point (shift+click on a point)
- addition of a point (click on a segment between points)
- moving a point 

Modifications on the curve can be constrained to be vertical (double arrow button at the bottom)  
Wheel mouse is used for zoom, and there is a zoom box functionality. Zoom is reset by 3rd button click (wheel click, in general)
Dragging the background pans the curve.

A curve can be copy/pasted to another curve (usual keyboard shortcuts)  
  
The numeric editing table can change the units to make reading more convenient (the file will still be saved in its original units)  
  
A backup file (.bak extension) is created after the first save. It is still a good idea to make manual backups at this stage.

# Building and running
You will need an installation of Node.js.  
If you want to build a binary package, yarn is also recommended.

## Running 
Clone or download the source code
Open a Node.js aware command line on the created folder type  
`npm install`  
to install dependencies  
then  
`npm start`  
Beware this will take about 1Gb on your hard drive !!!

## Building
Same as before but instead of `npm start` type `npm run make`  
You should get a folder under the **out** folder with the binary and supporting libraries (about 130Mb unzipped)  

# Todo
* Improve robustness
* Make the "About" popup
* Follow links in a file to be able to edit the whole aircraft configuration at once
* Allow to put scaled images in the background to use publicly available curves as templates (digitization)

# Future evolution
Extend the application to the full manipulation/creation of the file through block diagrams  
Find a lighter runtime ?