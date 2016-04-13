This is a typical FAST pipeline that can process raw FASTQ file into a rarefied OTU table, along with taxonomic information and detail structure within each OTU (I'll explain this later).

To begin with, I recommend you to read [this page](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder) about setting up the working environment first. There is an example data set that you can download for this pipeline (https://github.com/ZeweiSong/FAST_example/releases). If you following the [instruction](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder), you should have a working folder with everything all set for the commands in this page.

## 1. Quality Control

Let go to our working folder and take a look:

    cd ~/data_set
    ls -hl