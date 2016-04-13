In order to use the FAST pipeline, you will need to install several program before hand. This page is a general guide for getting these program ready, including the FAST package. All the commands should work under Linux or Mac OS. All programs should have corresponding Windows version, except for cutadapt.

Let's assume you have a working folder under this path:

`~/data_set/`

## 1. FAST package

Download the latest release of FAST package and move it to a bin folder.

    cd ~/data_set
    mkdir bin
    wget <a link to the last release of FAST>
    mv <move the FAST folder under the bin folder>

You can try the FAST package by running:

    python bin/fast.py -generate_mapping -h

## 2. cutadapt

Install cutadapt using pip. You can go to the installation instruction in the cutadapt webpage for more details (https://cutadapt.readthedocs.org/en/stable/index.html).

    pip install --user --upgrade cutadapt

The program will be install into `~/.local/bin`. You can summon in by using:
    ~/.local/bin/cutadapt --help
You can also copy the executive to your working folder:

    cp ~/.local/bin/cutadapt ~/data_set/bin/
    bin/cutadapt --help

## 3. VSEARCH

Download VSEARCH using wget. You may want to visit its release page and replace the http link with the last release (https://github.com/torognes/vsearch/releases).

    wget https://github.com/torognes/vsearch/releases/download/v1.10.2/vsearch-1.10.2-linux-x86_64.tar.gz
    mv <move the executive to the bin folder>

If you are using a Mac, remember to download the Mac OS version of VSEARCH.





