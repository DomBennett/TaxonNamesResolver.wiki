TaxonNamesResolver returns best guess taxonomic names and metadata for lists of taxonomic names by searching online taxonomic datasources through the [Global Names Resolver API](http://resolver.globalnames.biodinfo.org/). It attempts to find the best matching name by selecting names only under the parent taxonomic ID provided and those which are semantically most similar (based on the GNR's matching algorithms). It returns metadata associated with the primary datasource selected by the user (default NCBI). It attempts to maximise names resolution by searching the primary datasource and secondary datasources.

Example usage of TaxonNamesResolver is the conversion of taxonomic names (which may contain typos, defunct names etc.) into NCBI taxonomic IDs that could then be used to search for sequence data.

Use the command-line to simply find best guess taxonomic names and metadata for lists of names. Advanced features such as creating taxonomic dictionaries or generating a taxonomic tree, can be used by importing TaxonNamesResolver into a python session -- see examples below.

## Command-line usage
TaxonNamesResolver can be called by typing `TaxonNamesResolver.py` into a terminal/command prompt. We can see all available commands by typing `TaxonNamesResolver.py -h`, which displays the following:
```
usage: TaxonNamesResolver.py [-h] [-names NAMES] [-datasource DATASOURCE]
                             [-taxonid TAXONID] [--verbose] [--details]

optional arguments:
  -h, --help            show this help message and exit
  -names NAMES, -n NAMES
                        .txt file of taxonomic names
  -datasource DATASOURCE, -d DATASOURCE
                        taxonomic datasource by which names will be resolved
                        (default NCBI)
  -taxonid TAXONID, -t TAXONID
                        parent taxonomic ID
  --verbose             increase output verbosity
  --details             display information about the program
```

For example, to resolve a list of Hymenopteran names that are located in a file called 'names.txt' on the Desktop, we could type:
```
TaxonNamesResolver.py -n /Desktop/names.txt -t 7399 -d NCBI
```

Here we're specifying the parent taxonomic group ID with `-t` (use NCBI's taxonomy browser, e.g. for [Hymenoptera](http://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?mode=Info&id=7399&lvl=3&lin=f&keep=1&srchmode=1&unlock)) and we're searching against NCBI as the primary datasource with `-d`. (Note, for Windows file paths are specified with backslashes.)

TaxonNamesResolver will search each of the names from the list, returning its best guess and relevant taxonomic information (e.g. lineages and taxonomic IDs). These results are saved as JSON and CSV files and can be found in the output folder called `resolved_names`.

## Within python
### Running
The `taxon_names_resolver` is a python package and can be imported into a session and run, so:
```{python}
from taxon_names_resolver import Resolver
resolver = Resolver(input_file, datasource, taxon_id)
resolver.main()  # to run the search
resolver.write()  # to output the csv file
```

Different elements of the returned JSON file can be extracted using `.retrieve(key_term)`. This function will return a list for each resolved name based on the key_term given. The key_terms are:
* query_name -- name used to search datasources
* classification_path -- taxonomic lineage, according to main datasource
* data_source_title -- name of datasource
* match_type -- see http://resolver.globalnames.org/api
* score -- see http://resolver.globalnames.org/api
* classification_path_ranks -- the rank name for the lineage, no name specified by ''
* name_string -- the returned name in the datasorce
* canonical_form -- the name's canonical form (i.e. Genus species)
* classification_path_ids -- the taxonomic IDs for the lineage (datasource dependent)
* prescore -- see http://resolver.globalnames.org/api
* data_source_id -- GNR ID for datasource
* taxon_id -- taxonomic ID for the returned name (datasource dependent)
* gni_uuid -- Global Names Unique ID

### Generating a taxonomic tree
`taxTree` creates a Newick string from lists of names, lineages and ranks. It can be used in conjunction with `Resolver`, like:

```{python}
# IMPORT
from taxon_names_resolver import Resolver
from taxon_names_resolver import taxTree

# EXAMPLE NAMES
terms = ['Homo sapiens', 'Gorilla gorilla', 'Pongo pongo', 'Macca mulatta',
'Mus musculus', 'Ailuropoda melanoleuca', 'Ailurus fulgens',
'Chlorotalpa tytonis', 'Arabidopsis thaliana', 'Bacillus subtilus']

# RESOLVE
resolver = Resolver(terms=terms, datasource="NCBI")
resolver.main()

# CREATE TREE
ranks = resolver.retrieve('classification_path_ranks')
idents = resolver.retrieve('query_name')
lineages = resolver.retrieve('classification_path')
treestring = taxTree(idents, ranks, lineages)

# SAVE
with open('example.tre', 'w') as file:
    file.write(treestring)
```

![tree](https://raw.githubusercontent.com/DomBennett/TaxonNamesResolver/master/example.jpg "An example taxonomic tree")

The tree can be visualised with [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) or via one of these websites [Trex-Online](http://www.trex.uqam.ca/index.php?action=newick) or [ETE](http://etetoolkit.org/treeview/).

Alternatively it can be viewed in python using the following code:
```{python}
# IMPORT
from Bio import Phylo
from cStringIO import StringIO

# PROCESS
tree = Phylo.read(StringIO(treestring), "newick")  # Pass to Phylo
Phylo.draw_ascii(tree)  # Draw as ASCII
```

Or `R` if it has been saved as a .tre:
```{R}
# LIBRARY
library(ape)

# PROCESS
tree <- read.tree('example.tre')
plot(tree)
```

`taxTree` by default uses all the taxonomic levels available in NCBI's taxonomy. To change this use the argument `taxonomy` to select with which ranks you would like to build a tree, e.g.

```{python}
taxonomy = ['family', 'superfamily', 'order', 'class', 'kingdom', 'superkingdom']
treestring = taxTree(idents, ranks, lineages, taxonomy=taxonomy)
```