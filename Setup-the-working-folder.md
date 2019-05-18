In order to use the FAST pipeline, you will need to install several program before hand. This page is a general guide for getting these program ready, including the FAST package. All the commands should work under Linux or Mac OS. For Windows user, cutadapt and VSEARCH currently don't have Windows version, but you can run the pipeline under a virtual machine.

If you've already done so of just want to see what a pipeline looks like, go to [this page](https://github.com/ZeweiSong/FAST/wiki/An-example-pipeline).

Let's assume you have a working folder under this path:

`~/data_set/`

All the following command is executed under this folder.

## 1. FAST package

Download the latest release of FAST package and move it to a bin folder. Make sure to check the FAST release page to get the link to its latest version (https://github.com/ZeweiSong/FAST/releases).

    cd ~
    mkdir data_set
    cd data_set
    mkdir bin
    wget https://github.com/ZeweiSong/FAST/archive/FAST_v1.2.2.tar.gz
    tar -xvf FAST_v1.2.2.tar.gz
    mv FAST-FAST_v1.2.2 bin/FAST

You can now summon the main FAST script "fast.py" using Python:

    python bin/fast.py -generate_mapping -h

The script itself can also call Python, for example:

    bin/fast.py -generate_mapping -h

There are two shell script inside the folder `pipeline`. These are the commands used in the pair-end merge pipeline for [ITS1](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS1-Pipeline-Using-Both-Reads) and [ITS2](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS2-Pipeline-Using-Both-Reads).

## 2. cutadapt

Install cutadapt using pip. You can go to the installation instruction in the cutadapt webpage for more details (https://cutadapt.readthedocs.org/en/stable/index.html).

    pip install --user --upgrade cutadapt

The program will be install into `~/.local/bin`. You can summon in by using:

    ~/.local/bin/cutadapt --help

You can also copy the executive to your working folder:

    cp ~/.local/bin/cutadapt ~/data_set/bin/
    bin/cutadapt --help

Adding ~/.local/bin/ to your PATH is also a good idea.

## 3. VSEARCH

Download VSEARCH using wget. You may want to visit its [release page](https://github.com/torognes/vsearch/releases) and replace the link with the last release ([https://github.com/torognes/vsearch/releases](https://github.com/torognes/vsearch/releases)).

    wget https://github.com/torognes/vsearch/releases/download/v2.3.0/vsearch-2.3.0-linux-x86_64.tar.gz
    tar -xvf vsearch-2.3.0-linux-x86_64.tar.gz
    mv vsearch-2.3.0-linux-x86_64/bin/vsearch bin/
    rm -r vsearch-2.3.0-linux-x86_64/

If you are using a Mac, remember to download the Mac OS version of VSEARCH.

## 4. PEAR

Download PEAR using wget. An easier way is to visit their [website](http://sco.h-its.org/exelixis/web/software/pear/) and download the latest version.

    wget http://sco.h-its.org/exelixis/web/software/pear/files/pear-0.9.10-bin-64.tar.gz
    tar -xvf pear-0.9.10-bin-64.tar.gz
    mv pear-0.9.10-bin-64/pear-0.9.10-bin-64 bin/pear
    rm -r pear-0.9.10-bin-64

## 5. UNITE database

Download the latest release of UNITE database. You may want to check their resource page and get the link to the latest update (https://unite.ut.ee/repository.php). You can also download and unzip it in a GUI.

    mkdir database
    wget https://unite.ut.ee/sh_files/sh_general_release_22.08.2016.zip
    sudo apt-get install zip
    unzip sh_general_release_22.08.2016.zip
    mv sh_general_release_dynamic_22.08.2016.fasta database/
    rm -r developer

## 6. The example data set
I have complied several small data sets for quick testing of the FAST pipeline. You can download the latest data set here (https://github.com/ZeweiSong/FAST_example/releases), or using this command:

    wget https://github.com/ZeweiSong/FAST_example/archive/v1.1.tar.gz
    tar -xvf v1.1.tar.gz

In the folder FAST_example-1.0 there are several mini data set.

`ITS1` is an ITS1 data set containing six soil samples. It was used in [this pipeline](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS1-Pipeline-Using-Both-Reads).

`ITS2` is a similar ITS2 data set containing the exact sample soil samples.

If you want to use your own data, just put all the R1 FASTQ files in the folder "read1", and all the R2 FASTQ files in "read2". Follow [the ITS1 pipeline](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS1-Pipeline-Using-Both-Reads) for process pair-end merged sequences.

## 7. BLAST

BLAST is not not used in my latest pipeline.

Install BLAST using this command, or following its install instruction (http://www.ncbi.nlm.nih.gov/books/NBK52640/):

    sudo apt-get ncbi-blast+
    blastn -help

BLAST should add itself to your environment path, so you don't need to copy it to your working folder.

Then we can build the BLAST database

    makeblastdb -in database/sh_general_release_s_31.01.2016.fasta -dbtype nucl -out database/unite

You may see some error message like:

    Error: (803.7) Blast-def-line-set.E.title
    Bad char [0xEB] in VisibleString at byte 30

This is due to non-English characters in the records. Those records are still include in the database.

You should get three new files under the database folder, they consist the BLAST search database:

    unite.nhr
    unite.nin
    unite.nsq

## 8. Clean up

You can remove all compressed file now:

    rm *.gz
    rm *.zip

Here is what you should get under your working folder:

    bin/
        FAST/
            lib/
                __init__.py
                ....
            fast.py
            ...
        cutadapt
        vsearch
        pear
    database/
        sh_general_release_dynamic_22.08.2016.fasta
    ITS1/
        read1/
        read2/
    ITS2/
        read1/
        read2/