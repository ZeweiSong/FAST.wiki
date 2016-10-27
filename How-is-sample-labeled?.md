Before we merge all individual file together, we have to put a label to all sequence in that file, so we will be able to know that which sequences are from which sample.

Similar to Qiime, FAST used dash, "-", as the locator of sample name. For example, the first sequence in sample "SoilA" will be:

    SoilA_0

And the 100 sequence will be labeled as:

    SoilA_99

Both FAST and Qiime will use the "-" in sequence header to identify the sample name. This will be used for generate our OTU table (so you know how to group the sequence count).

In FAST, the option `-generate_mapping` will generate a mapping file, and it will try to guess the sample names for you. However, if you have multiple dash in your file name, for example `Soil_plotA_2001_R1_001.fastq`, the sample name will be identified as `Soil`.

If this is the case, just open the mapping file and change the first column into the right sample name. In Qiime, all "_" except for the last one will be changed to ".".