> #### Georeference Collections Specimens to Visualize Expeditions and Ecosystems in Space and Time

_**SPECIAL NOTE: This challenge has extensive scope, and could require a minimum of three teams working in parallel cooperation with each other to produce a full proof of concept and data transformation and visualization pipeline.**_

## Background

This challenge involves cleaning and/or parsing locality data (from where specimens were collected), as well as cleaning and updating taxonomic names of approximately 132,000 marine specimen records in the Division of Invertebrate Zoology database. In addition, the challenge is to populate georeferenced coordinates for as many localities as possible for all the museum’s marine animals so that we can visualize ecosystem communities over the last 150 years, a sub-challenge after the data are cleaned and georeferenced.

AMNH uses Axielle EMu as a specimen/object record database and our goal is to database all our specimens so we can extend our loan management capabilities and be able to reconstruct historical ecosystems and relate them to other environmental changes over time. 

This challenge will use the Mollusca, Crustacea and Other Invertebrate Phyla databases, as well as information from the databases that hold marine mammal information.
---

## Solutions

Prior work was done at the [Hack The Dinos](https://github.com/amnh/HacktheDinos/wiki) hackathon, for the challenge ["Dino Viz"](https://github.com/amnh/HacktheDinos/wiki/Dino-Viz), specifically the project ["RC-Pangea"](https://github.com/HackTheDinos/RC-pangea3).

* [The Welikia Project](https://welikia.org/): An inspirational comparison, showing what ecosystems and landscapes looked like in the Manhattan area in 1609.

Specimen name,
taxonomic hierarchy,
catalog number,
IRN,
Year/month collected,
Name of first collector,
Cleaning localities,
	(Getting georeference coordinates associated with locality)

Association with dates/years with expeditions
	(Georeference coordinates?),
	(Similar localities that aren't exact matches),
		{Can be aggregated within a "superset" of locality that is a larger area}

Output for EMu can be Excel or CSV files with given headers.

OUTPUTS OF MAPPING/MODELING

Ocean temperature over time
Here are some additional requirements for other possible solutions:

* _**Solution A.**_ We need a centralized tool for .

* _**Solution B.**_ It would be supremely useful to create .

---

## Resources
_**Be sure to check the [Online Resources and Data Sets page](https://github.com/amnh/HackTheDeep/wiki/Online-Resources-And-Data-Sets) to see if there might be any general purpose code or utilities you might use.**_

Data Cleansing and Transformation:
* [World Register of Marine Species](http://www.marinespecies.org/aphia.php?p=search): Authoritative database for marine species names & geographical distributions of these species
* [Library of Congress](http://id.loc.gov/): persons, corporations, subject headings, format, titles, geographic locations, roles
* [Getty, Thesaurus of Geographic Names](http://www.getty.edu/research/tools/vocabularies/tgn/): geographic locations

Georeferencing:
* [Geolocate for georeferencing](http://www.museum.tulane.edu/geolocate/): A tool to georeference localities
* [Joint Research Centre Fuzzy Gazeteer](http://dma.jrc.it/services/fuzzyg/): Another georeferencing tool.

Ecosystem mapping:
* [Bio7 ecological modeling](http://bio7.org/home-2/): An IDE for ecological modelling with tools for model creation, scientific image analysis, and statistical analysis. Check out the [user's guide](http://bio7.org/manual/Main.html).
* [AMNH records on the VertNet](http://portal.vertnet.org/p/american-museum-of-natural-history): You can search and download AMNH vertebrate records from VertNet 
* An AMNH hackathon team also created [RC-Pangea](https://github.com/HackTheDinos/RC-pangea3), an [animated display of plate tectonics and fossil locations](http://hackthedinos.github.io/RC-pangea3/public/).

---

> #### Challenge owner: [Christine Johnson](https://github.com/amnh/HackTheDeep/wiki/Christine-Johnson)