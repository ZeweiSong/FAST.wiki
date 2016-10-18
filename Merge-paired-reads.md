Scroll down to [the first command](https://github.com/ZeweiSong/FAST/wiki/Merge-paired-reads#1-download-the-example-file) if you want to skip the explanation part.

With the improved read length in high throughput sequencing, it is possible now to merge the paired reads (read1 and read2) into full length amplicons. This merging process sometimes is called "assemble", but merge or pair-end merge is a better term since assemble often refers to genome assembly.

One advantage of doing pair-end merge is that we can get full length amplicons. So we don't need to truncate our sequence to a fixed length. This also improve our alignment with the reference database.

Another advantage is that the information in Read2 is being used. So in the overlapped region, we have two sets of sequences that we can correct the base if the other base have higher quality. Calculating the quality score in the overlapped base is somehow a difficult problem. Some program, like mothur and PandaSeq, simply suggest not to use the after merging quality score. PEAR and USEARCH both have their own algorithm of calculate a "correct" quality score.

Although the famous USEARCH claimed that its algorithm is better than many others (http://www.drive5.com/usearch/manual/merge_bench.html), in my own testing on ITS1, ITS2, and 16S-V4 region, I found that [PEAR](http://sco.h-its.org/exelixis/web/software/pear/) performs equally well or better than USEARCH (version 8 and 9). In all of my testings, PEAR merged >90% of sequences, while in many cases USEARCH merged about 60%. The major reason is that by default, USEARCH discards a merged sequence if the overlapped region has more than 5 mis-matches. While this is a reasonable setting in dealing with fixed length amplicon, this is not appropriate for amplicons with varying length. Reads with longer overlap with have higher chance to have more mis-matches. After increase this setting from 5 to 20, USEARCH reaches the same recovery rate as PEAR.

I have tested multiple program using several data set. These includes PandaSeq, PEAR, USEARCH, VSEARCH, mothur, BBMap, and Trimmomatic. Overall, PEAR returns with the best result. I wil put on the detail testing result later, but feel free to contact me if you want to discuss about this. For the example below, I will use PEAR.

## 1. Download the example file and PEAR
    wget https://github.com/ZeweiSong/FAST_example/archive/v1.0.tar.gz
    tar xf v1.0.tar.gz
    mv FAST_example-v1.0/ITS1/ ./ITS1
This is a small data set contains three samples, each was sequenced twice on a single MiSeq machine with a read length of 300 bp. The Read1 and Read2 sequences are in ITS1/read1 and ITS1/read2 folder respectively. I randomly picked 20,000 sequences from each raw file to reduce the size of the data. You need to have the FAST pipeline under the example folder.

Go to the PEAR release page and download its latest version (<http://sco.h-its.org/exelixis/web/software/pear/>). Unzip it and put the executive file under your working folder. I would go for the 64 bit one.

## 2. Label and merge the files
Get the mapping files:

    cd ITS1
    bin/FAST/fast.py -generate_mapping -i read1 -o read1_map.txt
    bin/FAST/fast.py -generate_mapping -i read2 -o read2_map.txt

Labels all the files:

    bin/FAST/fast.py -add_labels -m read1_map.txt -i read1 -o read1_labeled -t 4
    bin/FAST/fast.py -add_labels -m read2_map.txt -i read2 -o read2_labeled -t 4

Merge all Read1 and Read2 files:

    bin/FAST/fast.py -merge_seqs -i read1_labeled -o read1.fastq
    bin/FAST/fast.py -merge_seqs -i read2_labeled -o read2.fastq

## 3. Remove adapters and merge
Use cutadapt to trim off adapters:
See [this page](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder#2-cutadapt) for install cutadapt.

    cutadapt -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -o read1.cut.fastq -p read2.cut.fastq read1.fastq read2.fastq

The sequences specified using "-a" and "-A" are the universal sequencing primer from Illumina. Change it if you are using a different sequencing primers. I would recommend checking with your sequencing agent to confirm the sequencing protocol.

Here is part of the report of cutadapt:

    Total read pairs processed:            120,000
      Read 1 with adapter:                  75,198 (62.7%)
      Read 2 with adapter:                  48,817 (40.7%)
    Pairs written (passing filters):       120,000 (100.0%)

62.7% of Read1 sequences contains part of the Read2 sequencing primer. This means that 62.7% of the Read1 sequences actually cover the full length of our targeted amplicon (ITS1 in this example).

Now we can pair the Read1 and Read2 sequences:

    pear -f read1.cut.fastq -r read2.cut.fastq -o merge.pear

Here is the report from PEAR:

    Assembled reads ...................: 113,767 / 120,000 (94.806%)
    Discarded reads ...................: 0 / 120,000 (0.000%)
    Not assembled reads ...............: 6,233 / 120,000 (5.194%)
    Assembled reads file...............: merge.pear.fastq.assembled.fastq
    Discarded reads file...............: merge.pear.fastq.discarded.fastq

94.8% of sequences have been merged and can be used for downstream quality control and OTU clustering.
Unassembled forward reads file.....: merge.pear.fastq.unassembled.forward.fastq
Unassembled reverse reads file.....: merge.pear.fastq.unassembled.reverse.fastq