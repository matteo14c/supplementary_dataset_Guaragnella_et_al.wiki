This repository contains supplementary files for Guaragnella et al (2019). 3 different tar archives are provided.
* Pfam.tar.gz contains all Pfam protein domains predictions for all the species considered in the paper. Predictions are provided in the form of a simple tabular text file.
* ALL_COGS.tar contains clusters of orthologous genes. Protein sequences of members of each cluster are reported in a multifasta file.
* Singletons.tar contains protein sequences of "species-specific" genes. That is genes identified in one species that did not recover an ortholog in any of the species considered in the study. A multi-fasta file is provided for each species.
* pfam_domains_singletons.tar contains PFAM domain annotation of species specific genes. One file per species. Species delineation is according to the keys defined in "decode_file.txt"
* decode_file.txt contains the keys for converting between the numerical identifiers used in the fasta files and the corresponding species