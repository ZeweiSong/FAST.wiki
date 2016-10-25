Using the [example ITS1 dataset](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder#6-the-example-data-set), let’s do pair-end merge using PEAR and USEARCH (version 9).

## 1. Label and merge files

    bin/FAST/fast.py -generate_mapping -i read1 -o read1_map.txt
    bin/FAST/fast.py -generate_mapping -i read2 -o read2_map.txt

    bin/FAST/fast.py -add_labels -m read1_map.txt -i read1 -o read1_labeled -t 4
    bin/FAST/fast.py -add_labels -m read2_map.txt -i read2 -o read2_labeled -t 4

    bin/FAST/fast.py -merge_seqs -i read1_labeled -o read1.fastq
    bin/FAST/fast.py -merge_seqs -i read2_labeled -o read2.fastq

## 2. Remove sequencing primers
    
    cutadapt -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -o read1.cut.fastq -p read2.cut.fastq read1.fastq read2.fastq

Let’s take a look at the cutadapt’s report:

    Total read pairs processed:            120,000
      Read 1 with adapter:                  75,198 (62.7%)
      Read 2 with adapter:                  48,817 (40.7%)
    Pairs written (passing filters):       120,000 (100.0%)

About half of Read1 and Read2 sequences contain part of the sequencing primers (or adapter). This means that the length of our targeted amplicon (ITS1 here) is shorter than the read length (300 bp in this example), and the sequencing primer has reached at the other end and start reading the other sequencing primer.

## 3. Pair-end merge
Pair-end merge using PEAR (default setting):

    pear -f read1.cut.fastq -r read2.cut.fastq -o merge.pear

Take a look at its report:

    Assembled reads ...................: 113,767 / 120,000 (94.806%)
    Discarded reads ...................: 0 / 120,000 (0.000%)
    Not assembled reads ...............: 6,233 / 120,000 (5.194%)

PEAR assembled 94.8% of sequences. PEAR cannot find a good alignment for the other 5.2% sequences.

***

How about USEARCH?

    usearch9 -fastq_mergepairs read1.cut.fastq -reverse read2.cut.fastq -fastqout merge.usearch.fastq -tabbedout tab.usearch.txt

Here is the report from USEARCH:

    Totals:
        120000  Pairs (120.0k)
         79567  Merged (79.6k, 66.31%)
         27972  Alignments with zero diffs (23.31%)
         34233  Too many diffs (> 5) (28.53%)
            17  Fwd too short (< 64) after tail trimming (0.01%)
             4  Rev too short (< 64) after tail trimming (0.00%)
          6179  No alignment found (5.15%)
             0  Alignment too short (< 16) (0.00%)
         37617  Staggered pairs (31.35%) merged & trimmed
        272.36  Mean alignment length
        284.85  Mean merged length
          0.29  Mean fwd expected errors
          2.51  Mean rev expected errors
          0.04  Mean merged expected errors

Well, only 66.3% of sequences have been assembled by USEARCH. However, another 28.53% have also been assembled, but were discarded because there are too many mismatches in the overlap region. By default, USEARCH discard an assembled sequence if the mismatches are more than 5. If we open the "tab.usearch.txt", we can see that many assembled sequences have overlap longer than 200 bp. With more than 2/3 of our read length being overlapped, it is better to tolerant more mismatches (most of them coming from the lower quality Read2), and correct those bases with Read1 information. 

What if we increase the tolerant threshold of USEARCH? We now set fastq_maxdiffpc as 10, which means the percentage of mismatches can be 10% of the overlap region. We also set the fastq_maxdiffs 300 to eliminate the absolute count of mismatches.

    usearch9 -fastq_mergepairs read1.cut.fastq -reverse read2.cut.fastq -fastqout merge.usearch2.fastq -fastq_maxdiffpct 10 -fastq_maxdiffs 300

It is now getting similar result as PEAR, 89.7% sequences were assembled.

    Totals:
        120000  Pairs (120.0k)
        107615  Merged (107.6k, 89.68%)
         27972  Alignments with zero diffs (23.31%)
          6185  Too many diffs (> 300) (5.15%)
            17  Fwd too short (< 64) after tail trimming (0.01%)
             4  Rev too short (< 64) after tail trimming (0.00%)
          6179  No alignment found (5.15%)
             0  Alignment too short (< 16) (0.00%)
         37617  Staggered pairs (31.35%) merged & trimmed
        272.51  Mean alignment length
        291.20  Mean merged length
          0.58  Mean fwd expected errors
          3.73  Mean rev expected errors
          0.10  Mean merged expected errors

I have also tested VSEARCH. It performed similar to USEARCH.

***

Another question is that are PEAR and USEARCH generate same assembled sequences? It is a daunting task to compare every single sequences (but is also interesting!), so let's just compare the number of sequences assembled divided by sequence length.

Here is what PEAR compare to default USEARCH setting:

![](https://s15.postimg.org/3ti0arg9n/Fig_1_Usearch_default.jpg)

Each point represent sequences with a certain length, and is colored. We can see USEARCH have lower number of assembled sequences at higher length, this makes sense. The numbers were much closer to that of PEAR when we increase the tolerant threshold of USEARCH:

![](https://s18.postimg.org/ftg7hcrh5/Fig_2_Usearch_increased.jpg)

How about the 5% unassembled reads? These could be real amplicons that have long ITS1 region, but I've noticed that the quality is much lower for these reads comparing to the total reads, so this could also be sequencing error.

## 4. Is the read length enough?

Let take a look the length distribution of ITS1 region in the UNITE database. The ITS1 and ITS2 region of all sequences in UNITE were predicted using ITSx. This is the length distribution of ITS1 in UNITE:

![](https://s5.postimg.org/41uwzzmav/Fig_3_ITS1_length_distribution.jpg)

The sequencing primers UMGC used for ITS1 region are ITS1F and ITS2. Including primers, there are a 67 bp and 49 bp conservative region at the head and tail of each sequence that represent SSU and 5.8 region. These 67 bp head and 49 bp has been confirmed by ITSx in the same way we cut the UNITE sequences.

For a HiSeq 250 bp run, if we assume a minimum overlap of 20 bp, after cutting the conservative head and tail, we end up with a maximum length of 364 bp (250 + 250 - 20 - 67 - 49 = 364). There are 52,961 sequences in UNITE that has ITS1 identified, and 52,268 (98.6%) has a length less than 364 bp. In another word, we are going to miss 693 records in the UNITE database. It would be interesting to see who they are.

If MiSeq 300 bp was used, we will be able to identify 52,624 (99.4%) species in UNITE.

I've also noticed that some species have multiple records in UNITE and have different length of ITS1, for example, there are three Cantharellus cibarius with differnt ITS1 length:

                                                       ITS1_Len	     ITS2_Len	5.8S_Len

    Cantharellus_cibarius|DQ200926|SH181064.07FU       799	          323	     200
    Cantharellus_cibarius|KF636761|SH004564.07FU       554	          141	     200
    Cantharellus_cibarius|AB453024|SH024008.07FU       324	          170	     199

Are these species with different ITS1, or sequencing error? 98 or 99% seems high, but this is an open question left to the user whether or not to use pair-end merge.

## 5. How about ITS2 region?

Let's take a look at a ITS2 dataset using the exact samples. Same as processing ITS1 data, we will lable, merge all files, and will remove the same sequencing primers from all reads.

Pair-end merge using PEAR (default setting):

    pear -f read1.cut.fastq -r read2.cut.fastq -o merge.pear

We got 98.5% sequences merged, this is better than that of ITS1 dataset:

    Assembled reads ...................: 118,198 / 120,000 (98.498%)
    Discarded reads ...................: 0 / 120,000 (0.000%)
    Not assembled reads ...............: 1,802 / 120,000 (1.502%)

Let's compare quality of original reads with the not assembled reads:

Read1 after removing R2 sequencing primer, looks good:

![](https://s5.postimg.org/qgclg7p2f/Read1_cut_base.jpg)

Read1 not assembled reads, there is a drop on quality:

![](https://s5.postimg.org/xkuep8wbr/Read1_notassembled.jpg)

Read2 after removing R1 sequencing primer, still a normal quality profile:

![](https://s5.postimg.org/x9cychfvr/Read2_cut_base.jpg)

Read2 not assembled reads, the quality of these reads are really bad!

![](https://s5.postimg.org/utb4ymxt3/Read2_notassembled.jpg)

Based on these quality profile, it is highly possible that the majority of these 1.5% sequences are bad reads instead of true sequences, especially for the Read2 data. With too many error, it is not possible to find an alignment. There is still chance that true ITS2 segments are present in these sequences, but should be in a much lower amount. These sequences are high possible to be discarded or be trimmer to a very short length if we only use Read1 data and perform a quality trimming.