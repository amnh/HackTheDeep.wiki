> #### Create Tools to Automate Rendering 3D Models of Marine Microbes from 2D Cross-sections

## Background

Automate the transition from a series of parallel image planes through a marine microbe to a 3D computer model of its structure. 2 specific tacks: (1) Pre-processing -- Specimens for the Museum's transmission electron microscope (TEM) are cut very thinly, and distort in the process. They need to be aligned with one another, and then adjusted to compensate for nonlinear compression, skew, and other distortions. (2) Post-processing -- Once the images are combined into a model, the outlines of smooth structures are invariably highly erratic, and need to be "cleaned up". Think of a string of beads dropped on the floor. We need an automated way to pull the string taut, and have the beads line up, without making them completely straight. (2n solutions) {Aaron Heiss} ??

resin mounted microorganism culture sample
Using a diamond knife, will cut 50 nanometer cross sections
Diamond is machined to nearly atomic thinness
ultramicrotome

Liquid cultures of Ancyromonas sigmoides (syn. Planomonas mylnikovi) strain B-70 of Mylnikov, CCAP 1958/3 (Cavalier- Smith et al. 2008; Heiss et al. 2010; Mylnikov 1990) were observed by light microscopy using a 100x oil-immersion objective with a 1.6x “optovar” magnifier and phase-contrast optics. Images were captured using a Zeiss Axiocam HR 1.4- megapixel digital camera.
Prior to fixation for TEM, cells were pelleted by centrifugation at 3,000 × g for 20 minutes. They were then transferred to 200-  m-deep brass planchettes that had been previously coated in
hexadecene and allowed to dry. Each planchette was covered with another of the same depth, flat side opposed to the cav- ity containing the specimen. The samples were high-pressure frozen using a BAL-TEC HPM 010 High Pressure Freezer. Specimens, still in planchettes, were transferred to microporous pots under liquid nitrogen, and covered with frozen HPLC-grade acetone. The temperature of these was raised from -160◦C to -85◦C by 15◦C/hr and then held at -85◦C for 24hours. The planchettes were transferred to fresh pots containing 2% OsO4 and 0.1% glutaraldehyde in HPLC-grade acetone, and kept for a further 26 hours at -85 ◦C. Specimens were warmed by 2 ◦C/hr to -30 ◦C, being held at -60 ◦C for 8 hours and at -30 ◦C for 24.5 hours, and subsequently by 1 ◦ C/hr to -20 ◦ C, at which point they were transferred first to a -20◦C freezer and then to a 4◦C refrigerator, each for 24hours. After this, they were allowed to warm to room temperature in a fume hood for 4 hours, subjected to three washes of 100% acetone for 20minutes each, and removed from their planchettes. Specimens were subjected to a 10%–25%–50%–75% series of TAAB resin in acetone for 2 hours each before being transferred through 10 changes of 100% TAAB resin, each pure resin change lasting 12 hours except for the second, which was for 8 hours. The resin was polymerised at 70◦C for 24hours. Blocks were sectioned at 70 and 50 nm thicknesses on an ultramicrotome. Ribbons were mounted on 2 mm slot grids and placed on 40-60 nm thick pioloform film using the method of Rowley and Moran (1975). Grids were stained using a saturated uranyl acetate solution in 50% (v/v) ethanol for 1 minute and Reynold’s lead citrate for 2 minutes.
Transmission electron microscopy was performed on an electron microscope fitted with a rotating specimen holder and a tilting stage (with which tilt angles up to 35◦ were employed). Specimen images were observed, and series from eight cells (20-30 sections each) captured, with a 1-megapixel digital cam- era. Series were aligned along one or both of the two basal bodies. We captured additional images from single sections, as well as shorter, unaligned series, from other cells. Some indi- vidual images were captured on 4- and 11-megapixel cameras. For two of the series (one aligned with each of the two basal bodies), we manually annotated the digital images using a draw- ing program, and imported the vector data from the annotated images into a 3D modelling program, with which models were constructed. These models were compared with one another, and corrections were made by reference to unmodelled series.



c1Us5060B05.jpg

cell number -> magnification -> grid -> section -> ribbon -> slice


One megapixel image to 10 megapixel image
3624 2672


For reconstruction of microtubules, highest number of slices create as many as 86, as few as 18



Step One: register the orientation of the slices so that changing shapes line up
What do we focus on? The contour of the membrane of the organism

Step Two: image adjustment of contrast and shading; can also have oil spots, uranium staining artifacts and other image artifacts to clean up (detect artifacts)

Step Three: Create each image as a layer in the application and allow the marking of shape and positions of microtubules

Step Four: Using known dimensions of depth of layer and length and width of specimen, create 3D "building blocks" of tubule structures

Step Five: Export the reconstruction of tubules as a Maya file

Step Final: Save the entire thing in a file format so that it can be gone back to later to add additional missing tubes or fixes
