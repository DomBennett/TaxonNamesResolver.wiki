# Command-line usage
Open a terminal/command prompt and type: `TaxonNamesResolver.py`. The program will then ask for: a filepath to a list of names, the datasource you wish to search against and a taxonomic ID of a parent clade for names given (optional). It will then search online and write results to 'resolved_names' folder in the working directory.

# Within python
## Running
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

## Generating a taxonomic tree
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