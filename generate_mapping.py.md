generate_mapping.py

##### Description

Generate a mapping file for add_labels.py. User need to specify a folder that contains all raw sequence files. The script will try to parse out the sample name and read type from each file name. Current version will parse the file name according to the format used by the University of Minnesota Genomic Center.

An example sequence file may looks like:

`SampleA_S12_L001_R1_001.fastq`

The resulting mapping file is NOT a Qiime meta-mapping file, but can be easily converted to a Qiime mapping file with in a text editor or EXCEL.

##### Usage

`python generate_mapping.py -i input_folder -o output_mapping.txt`

##### Arguments

`-i` input folder that contains all raw sequence files

`-o` output text file for the mapping