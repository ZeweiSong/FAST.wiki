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


