This file holds complete state of all random generators, seeds and basic run info.

File is formatted as XML document, odrer of the directives **IS RELEVANT** -- genome order determines the order when loading population. Although this may be irrelevant in most cases, be aware of it, because it may influence the statistics and bit-to-bit repeatability. The file is validated as XML when loaded -- if not valid, program will refuse to load it. Exact file name can be found in EACirc constants for files. (currently _population.xml_)

_Note: If not said differently, for bool variables is any non-zero value considered as '1'_

## XML strucutre

root element: eacirc_population

* **population_size**  
  number of genomes in a population
* **circuit dimensions**  
  * **num_layers**  
    gggg
  * **size_layer**  
    bbb
  * **size_input_layer**  
    ggg
  * **size_output_layer**  
    ggg
* **population**  
  wrapper element for individual genomes
  * **genome**  
    full genome value in binary format (genome_size x unsigned char)  
    individual genes are represented in numerical form, separated by space  
    circuit layers are separated by 3 consecutive spaces (alternating connector layers and function layers)