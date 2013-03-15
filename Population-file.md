This file holds complete state of all random generators, seeds and basic run info.

File is formatted as XML document, odrer of the directives **IS RELEVANT** -- genome order determines the order when loading population. Although this may be irrelevant in most cases, be aware of it, because it may influence the statistics and bit-to-bit repeatability. The file is validated as XML when loaded -- if not valid, program will refuse to load it. Exact file name can be found in EACirc constants for files. (currently _population.xml_)

_Note: If not said differently, for bool variables is any non-zero value considered as '1'_

## XML strucutre

root element: eacirc_population

* **population_size**  
  number of genomes in a population
* **genome_size**  
  size of individual genome
* **population**  
  wrapper element for individual genomes
  * **genome**  
    full genome value in binary format (genome_size x unsigned char)  
    for details about the genome binary format see [Circuit files description](Circuit-files)
