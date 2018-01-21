> #### Create Tools to Automate Rendering 3D Models of Marine Microbes from 2D Cross-sections

## Background

The oceans are home to uncountable multitudes of micro-organisms.

Automate the transition from a series of parallel image planes through a marine microbe to a 3D computer model of its structure. 2 specific tacks: (1) Pre-processing -- Specimens for the Museum's transmission electron microscope (TEM) are cut very thinly, and distort in the process. They need to be aligned with one another, and then adjusted to compensate for nonlinear compression, skew, and other distortions. (2) Post-processing -- Once the images are combined into a model, the outlines of smooth structures are invariably highly erratic, and need to be "cleaned up". Think of a string of beads dropped on the floor. We need an automated way to pull the string taut, and have the beads line up, without making them completely straight. (2n solutions) {Aaron Heiss} ??

The process of creating and imaging cross-sections of single-celled organisms is extensive. First, cultures of the organisms are prepared with various drying and freezing techniques prior to being fixed in a resin. The hardened resin sample is then repeated cut into 50-70 nanometer thin "deli slices" by an ultramicrotome which uses a diamond knife honed to the thinness of atoms. The cross-sectioned slices are arranged across tiny discs and stained with a mixture of oil and depleted uranium; these discs are then ready to fit into an electron microscope to be imaged via transmission electron microscopy (TEM) and captured with digital cameras.

![](https://github.com/amnh/HackTheDeep/blob/master/images/iron_out_the_kinks_prep.jpg)
_**Left, a resin sample in the microtome; Right, depleted uranium solution**_




For reconstruction of microtubules, highest number of slices create as many as 86, as few as 18



c1Us5060B05.jpg

cell number -> magnification -> grid -> section -> ribbon -> slice

One megapixel image to 10 megapixel image
3624 2672


Step One: register the orientation of the slices so that changing shapes line up
What do we focus on? The contour of the membrane of the organism

Step Two: image adjustment of contrast and shading; can also have oil spots, uranium staining artifacts and other image artifacts to clean up (detect artifacts)

Step Three: Create each image as a layer in the application and allow the marking of shape and positions of microtubules

Step Four: Using known dimensions of depth of layer and length and width of specimen, create 3D "building blocks" of tubule structures

Step Five: Export the reconstruction of tubules as a Maya file

Step Final: Save the entire thing in a file format so that it can be gone back to later to add additional missing tubes or fixes
