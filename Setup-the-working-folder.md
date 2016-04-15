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
    wget https://github.com/ZeweiSong/FAST/archive/FAST_v1.0.tar.gz
    tar -xzf FAST_v1.0.tar.gz
    mv FAST-FAST_v1.0 bin/FAST

You can now summon the main FAST script "fast.py" using Python:

    python bin/fast.py -generate_mapping -h

The script itself can also call Python, for example:

    bin/fast.py -generate_mapping -h

## 2. cutadapt

Install cutadapt using pip. You can go to the installation instruction in the cutadapt webpage for more details (https://cutadapt.readthedocs.org/en/stable/index.html).

    pip install --user --upgrade cutadapt

The program will be install into `~/.local/bin`. You can summon in by using:

    ~/.local/bin/cutadapt --help

You can also copy the executive to your working folder:

    cp ~/.local/bin/cutadapt ~/data_set/bin/
    bin/cutadapt --help

## 3. VSEARCH

Download VSEARCH using wget. You may want to visit its release page and replace the link with the last release (https://github.com/torognes/vsearch/releases).

    wget https://github.com/torognes/vsearch/releases/download/v1.10.2/vsearch-1.10.2-linux-x86_64.tar.gz
    tar -xzf vsearch-1.11.1-linux-x86_64.tar.gz
    mv vsearch-1.11.1-linux-x86_64/bin/vsearch bin/
    rm -r vsearch-1.11.1-linux-x86_64/

If you are using a Mac, remember to download the Mac OS version of VSEARCH.

## 4. BLAST

Install BLAST using this command, or following its install instruction (http://www.ncbi.nlm.nih.gov/books/NBK52640/):

    sudo apt-get ncbi-blast+
    blastn -help

BLAST should add itself to your environment path, so you don't need to copy it to your working folder.

## 5. UNITE database

Download the latest release of UNITE database. You may want to check their resource page and get the link to the latest update (https://unite.ut.ee/repository.php).

    mkdir database
    wget https://unite.ut.ee/sh_files/sh_general_release_s_31.01.2016.zip
    sudo apt-get install zip
    unzip sh_general_release_s_31.01.2016.zip
    mv sh_general_release_s_31.01.2016.fasta database/
    rm -r developer

Now we can use the FASTA file to build a BLAST database for taxonomic assignment. But before that, I prefer to filter the UNITE records to get rid of any "unidentified" fungus.

    bin/FAST/fast.py -filter_database -i database/sh_general_release_s_31.01.2016.fasta -o database/unite_filter.fasta

Then we can build the BLAST database

    makeblastdb -in database/unite_filter.fasta -dbtype nucl -out database/unite_filter

You may see some error message like:

    Error: (803.7) Blast-def-line-set.E.title
    Bad char [0xEB] in VisibleString at byte 30

This is due to non-English characters in the records. Those records are still include in the database.

You should get three new files under the database folder, they consist the BLAST search database:

    unite_filter.nhr
    unite_filter.nin
    unite_filter.nsq

## 6. The example data set
I have complied a small data set for quick testing of the FAST pipeline. This data set contains 25 FASTQ files, each is a random sampling of 10,000 sequences from a soil fungal data set. You can download the latest data set here (https://github.com/ZeweiSong/FAST_example/releases), or using this command:

    wget https://github.com/ZeweiSong/FAST_example/archive/FAST_Fungi_ITS1_Read1_v1.0.tar.gz
    tar xzy FAST_Fungi_ITS1_Read1_v1.0.tar.gz
    mv FAST_example-0.1/read1/ ./read1
    rm -r FAST_example-0.1/

If you want to use your own data, just put all the R1 FASTQ file in the folder `read1`. It is also possible to do pair-end merge. I will open a new page about this later.

## 7. Clean up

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
    database/
        unite_filter.nhr
        unite_filter.nin
        unite_filter.nsq
    read1/
        13-2_S4_L001_R1_001.fastq
        44-3_S8_L001_R1_001.fastq
        ...