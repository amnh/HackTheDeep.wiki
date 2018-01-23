> #### Use Computer Vision to Count the Segments of or Identify Other Characteristics of Trilobites

## Background

_**Text below from ["The Orders Of Trilobites - Order From Chaos"](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/the-orders-of-trilobites-order-from-chaos).**_

> Trilobites feature an almost dizzying array of sizes, shapes, spines and segments. Their body plans, while all following a fundamentally similar three-lobed pattern, present an incredible diversity of design. Some trilobite species reached lengths in excess of two feet. Others never exceeded a fraction of an inch. Some had multi-faceted eyes sitting atop three-inch stalks... others had no eyes at all...

> In all honesty, despite the best efforts put forth by the brightest minds in the paleontological world, there is still much debate and discussion when it comes to the topic of how to best organize trilobites into sub-groups (also called sub-clades). Treatises have been published on the subject, and papers written... and then rewritten. And even then, there is still often controversy, if not outright derision, surrounding some of the taxonomic classifications that in recent years have been handed down from the Mount Olympus of trilobite research.

![](https://github.com/amnh/HackTheDeep/blob/master/images/trilobites.jpg)
_**Representatives of current orders of trilobites**_

> Depending on who you ask, there are from nine to twelve trilobite orders, plus a bunch of sub-sub-groups (families) that are uncertainly placed in some orders. These orders are meant to represent large groups with shared ancestry (i.e., the groups also reflect evolutionary history), and include: **Proetida, Asaphida, Phacopida, Lichida, Ptychopariida, Harpida, Corynexochida, Redlichiida and Odontopleurida (shown above, left to right top to bottom)**. There is arguably another order, Agnostida (bottom right), whose diminutive species are contested as being "true" trilobites by some members of the fossil community--at least one subclade may fact be more closely related to crustaceans. 

---

## Solutions

We are wondering if it is possible to use computer vision to collect data related to all of this crazy diversity from images of trilobites. The museum has an extensive amount of content regarding trilobites, including a great deal of imagery. Three useful datasets would be:
1) The exoskeleton is divided into three regions from the front to the back: the cephalon (head), the thorax (middle region made up of many elongate articulated segments), and the pygidium (the tail). Segments were added to the thorax during growth until they reached a point where no more segments were added. The final number of segments varied among species. HOW MANY SEGMENTS ARE THERE IN THE THORAX OF EACH SPECIMEN? Note that sometimes it is difficult to tell when the thorax ends and the pygidium begins because the pygidium is made up of fused segments. It would be useful to also know how certain the segment count for any particular image is.
2) WHICH SEGMENTS HAVE MACRO-SPINES? For example, some species have large spines extending from one of the segments, and it appears (anecdotally) that the spine is usually attached to the third segment. How frequent is this really? Are there other segments that have them and how frequent are those? Are the species that are similar in this respect closely related (e.g., in the same order)? We might be able to use this information to learn more about developmental constraints on growth in trilobites.
3) As trilobites grew, each region grew at different rates. Because of this variation, the relative lengths of different parts changed over development. We have developed models that describe this growth, and by tinkering with the input and growth rate parameters, we can make trilobites of different size and different relative proportions. Now we need to collect empirical data. WHAT ARE THE LENGTHS OF THE DIFFERENT REGIONS? You'll notice that a lot of images do not have scale bars--so unfortunate!  But we do have coarse estimates of their overall length and we can use this to convert the lengths in pixels into lengths in mm. RELATIVE LENGTHS WOULD ALSO BE JUST FINE.

Some possible solutions might be:

* _**A solution involving a thing.**_ What's the best way to make this thing?

* _**Anything else you can think of!**_

---

## Resources

* [AMNH Trilobite Website](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website): A comprehensive resource containing information about the classification, time periods, localities, and other content and data related to trilobites.
* [AMNH Master Gallery of Trilobites A-C](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-a-c)
* [AMNH Master Gallery of Trilobites D-I](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-d-i)
* [AMNH Master Gallery of Trilobites J-P](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-j-p)
* [AMNH Master Gallery of Trilobites Q-Z](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/gallery-of-trilobites/master-gallery-of-all-website-trilobites-q-z)
* [AMNH Trilobite images folder](https://www.amnh.org/our-research/paleontology/paleontology-faq/trilobite-website/trilobites-dl/trilobite-images-folder): This image folder contains 840+ images of trilobites with text denoting their species.

---

> #### Challenge owner: [Melanie Hopkins](https://github.com/amnh/HackTheDeep/wiki/Melanie-Hopkins)