> #### Use Computer Vision and 3D Modeling to Identify Fossil Fragments of Shells, Bivalves, Trilobites

## Background

_**You can read more about trilobites in the [Trilobite Vision](https://github.com/amnh/HackTheDeep/wiki/Trilobite-Vision) challenge**_

The idea is to identify fragmented pieces of shells, bivalves, trilobites. The theory is that we could take a 3D model of an organism, then programmatically "shatter" it into pieces, and randomly rotate the shattered pieces to generate a training set of images that could possibly identify the fragment.

![](https://github.com/amnh/HackTheDeep/blob/master/images/Cryptolithus_lorettensis.jpg)
_**Complete fossil exoskeleton of the trilobite Cryptolithus (here Cryptolithus lorettensis), order Asaphida**_

---

## Solutions

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_

**Subproject 1:**
**400-million-year-old trilobites**

![](https://github.com/amnh/HackTheDeep/blob/master/images/crypto.gif)
_**Fragments of trilobite species Cryptolithus cranidia (here Cryptolithus tesselatus) on a 1cm grid**_

**What is needed:**

* 3D models of _Cryptolithus tesselatus_ 1) cephalon (head), 2) thoracic segments, 3) pygidium (tail)

* Set of images of just cephala, different orientations, different degrees of fragmentation

* Set of images of known mix of specimens including all _Cryptolithus tesselatus_ parts, different orientations, different degrees of fragmentation

**Subproject 2:**
**2-million-year-old mollusk communities**

**What is needed:**

* 3D models of 1) _Lirobitticum rugatum_ (gastropod), 2) _Cyclocardia occidentalis_ (bivalve), need to be stl or ply files?

* Set of images of just specimens of _Lirobitticum rugatum_, different orientations, different degrees of fragmentation

* Set of images of just specimens of _Cyclocardia occidentalis_, different orientations, different degrees of fragmentation

* Set of images of known mix of specimens including _Lirobitticum rugatum_ and _Cyclocardia occidentalis_, different orientations, different degrees of fragmentation


CSG - using booleans to split, specific libraraes

OpenVDB

Animation libraries, check for open source, Disney, Dreamworks, Pixar

How much data is there? - photographed and digitized fragments

It takes time to train with the rigs, even in the 24 hours hackathon timeframe

Experiment with image segmentation - algorithm OFX image seg based on a paper

PCL (Point Cloud Library) has a bunch of tools to deal with 3D point cloud data and might be used to match objects. Has been used to combine multiple depth camera inputs, not sure it'll work but it might be an interesting experiment to try: http://docs.pointclouds.org/trunk/group__registration.html

---

## Resources

* [A Link To A Resource](https://www.amnh.org/): This is a valuable resource.

---

> #### Challenge owner: [Melanie Hopkins](https://github.com/amnh/HackTheDeep/wiki/Melanie-Hopkins)