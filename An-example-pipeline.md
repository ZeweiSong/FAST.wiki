This is a typical FAST pipeline that can process raw FASTQ file into a rarefied OTU table, along with taxonomic information and detail structure within each OTU (I'll explain this later).

To begin with, I recommend you to read [this page](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder) about setting up the working environment first. There is an example data set that you can download for this pipeline (https://github.com/ZeweiSong/FAST_example/releases). If you following the [instruction](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder), you should have a working folder with everything all set for the commands in this page.

For all FAST command, you can get help by using `-h` following the specific function. For example:

    bin/FAST/fast.py -generate_mapping -h

## 1. Quality Control

Let go to our working folder and take a look:

    cd ~/data_set
    ls -hl

You should have a similar content like [this](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder#7-clean-up)

All of our raw R1 FASTQ files (forward read on Illumia machine) are now in the `read1` folder. Let us generate a mapping file:

    bin/FAST/fast.py -generate_mapping -i read

Take a look at the mapping file (by default it will be `mapping.txt`). The sample name is recognize by the first "_" (which means underscore should not be used to name your samples). This is the exactly same style used by QIIME.

Now we can rename all sequences with their corresponding sample name and a serial number:

    bin/FAST/fast.py -add_labels -m mapping.txt -i read1 -o read1_labeled -t 4

`-t` sets the number of CPU to be used, usually it is 4 for an Intel i5 or i7 CPU.

Merge all labeled sequences into a single FASTQ file:

    bin/FAST/fast.py -merge_seqs -i read1_labeled -o raw.fastq

Use cutadapt to remove PCR primers:
    
    bin/cutadapt raw.fastq -a GCATCGATGAAGAACGCAGC -g CTTGGTCATTTAGAGGAAGTAA -o raw.cut.fastq --time=

