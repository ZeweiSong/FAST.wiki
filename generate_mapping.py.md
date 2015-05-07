generate_mapping.py

##### Description

Generate a mapping file for add_labels.py. User need to specify a folder that contains all raw sequence files. The script will try to parse out the sample name and read type from each file name. Current version will parse the file name according to the format used by the University of Minnesota Genomic Center.

An example sequence file may looks like:

`SampleA_S12_L001_R1_001.fastq`


