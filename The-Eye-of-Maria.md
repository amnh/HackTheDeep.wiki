> #### Build Simulations to Model the Effect of a Hurricane on Objects Drifting in the Ocean

## Background

Understand what would be the effect of the eye of a hurricane on any object drifting or sailing in the ocean. Use data of drifters released in the tropical Atlantic during summer 2016 and 2017. For a more complete dataset they can use http://www.aoml.noaa.gov/envids/gld/FtpInterpolatedInstructions.php. Hurricane pathways would be easy to find through http://www.nhc.noaa.gov. (**n solutions**) {_David Lindo_} **_??_**  ---GREAT---

I initially used my own codes that involve using Runge Kutta 4 interpolation schemes (poorly commented codes I wrote in bash and awk, or in fortran). However, last couple of years the scale of my simulations has increased exponentially, both in physical size (from few km to basin scale) and in number of particles (from hundreds to millions). Therefore I am using open source packages such as tracPy https://na01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fkthyng%2Ftracpy&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=S77dIu24S2cBmYkRtVNiZojottJE68TKTLe8DAjoxcA%3D&reserved=0. I run this on NSF XSEDE. I can invite a couple of people to my project on XSEDE if needed, or write a short punchy proposal for extra computing time.

> 2) What visualization tool did you use when you made the 3D topographic maps, I believe for the Gulf of Mexico parts of the presentation (or maybe it was the maps in your latest paper)?

I assume you are talking about the rendered 3D image of the BP oil in the Gulf, rising and turning like a corkscrew. I made that with Blender. I think Maya also can achieve similar visualizations. I had an extremely tight deadline to learn a new 3D software and produce results, and Blender worked well.

> 3) I'm curious about the hardware / technical specifications of the drifters - how are those made? Or are they purchased? Are the specs available somewhere?

Okay, broadly there are two types of drifters, the biodegradable and the Argo floats.

The biodegradable (wooden) drifters I can made them myself. I made two of them for a test in Belize. I got a small grant this summer and four high school students were invited to make a biodegradable with me one in about a week. Materials costs are $500 per drifter. Attached my mini proposal for biodegradable drifters if needed.

The drifters that I showed on my presentation are NOAA SVP drifters. They cost $3,500 each and specs are here:

Short version: https://na01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.metocean.com%2Fwp-content%2Fuploads%2F2017%2F09%2Fisvp_1.pdf%3Fx54403&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=6K8hbsTKHNJSSdRvZelCWDJkEG8k8m6Vs5rnsEjPK1A%3D&reserved=0
Long version: https://na01.safelinks.protection.outlook.com/?url=https%3A%2F%2Flibrary.wmo.int%2Fpmb_ged%2Fdbcp_4_en.pdf&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=wP9yC4X1vUwfZMBR6opIIKr4lurr9KM1jlMOmbBiVAk%3D&reserved=0

Because of a long term (~8 yr) collaboration with the NOAA lab in Miami I usually get “donations” of NOAA SVP drifters. I have obtained 30 “donations” so far. The informal deal is that I get the drifters for free (sometimes also free shipping) if myself or my students deploy them in the ocean. Then we share the data and sometimes publications.

> 4) MOST IMPORTANTLY:  What are your sources for topographic data? The Science Visualization Group here at the museum is interested in creating a 3D "flyable" simulation using their OpenSpace real-time rendering software that we could play on the Hayden Planetarium dome. They've already done it with HIRISE infrared data to model the surface of Mars, so we'd like to get our hands on some of your oceanic topographic data ASAP so we can determine if making an OpenSpace 3D environment is doable in time for the hackathon.


1 arc min (~1800 m at the equator, higher res as we go north and south):
https://na01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.ngdc.noaa.gov%2Fmgg%2Fglobal%2F&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=7c3rXnA8k8ykGhfRfiGQSOjCuS8Cy5tlH0amov4fpu8%3D&reserved=0

30 arc sec (~900 m at the equator, higher as we go north and south)
https://na01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.gebco.net%2Fdata_and_products%2Fgridded_bathymetry_data%2Fgebco_30_second_grid%2F&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=h9qWp44Nd2gV0ib2DrBAmtPBbHRM1mg0mW%2F5fKKMXik%3D&reserved=0

These spatial resolutions are excellent for global, basin (eg. Pacific) or sub-basin (eg. Gulf of Mexico) scales. If you want a detailed beautiful underwater flight around a very small domain (eg Belizean Barrier Reef) you will miss some underwater features with ETOPO or GEBCO. I have a 500 m res bathymetry for Belize, and I can activate my contacts if needed for other small regions.

Pictures and videos on Dropbox:

https://na01.safelinks.protection.outlook.com/?url=http%3A%2F%2Fbit.ly%2F2kc55Wb&data=01%7C01%7Cmcaprio%40amnh.org%7Cf6b3508155494e6f0bae08d53e775cfa%7Cbe0003e8c6b9496883aeb34586974b76%7C0&sdata=4miUVABAfWlUYM5sWygU4wfwypVH2XCtXp%2FSlSLWTCA%3D&reserved=0

That all I have now. Flying to Europe with as baby girl as a backpack in a few hours today. I wish you the very best for your marriage! Have fun wherever the trip takes you! 
