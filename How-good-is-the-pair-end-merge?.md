Using the example ITS1 dataset, let’s do pair-end merge using PEAR and USEARCH (version 9).
## 1. Label and merge files

    fast.py -generate_mapping -i read1 -o read1_map.txt
    fast.py -generate_mapping -i read2 -o read2_map.txt

    fast.py -add_labels -m read1_map.txt -i read1 -o read1_labeled -t 4
    fast.py -add_labels -m read2_map.txt -i read2 -o read2_labeled -t 4

    fast.py -merge_seqs -i read1_labeled -o read1.fastq
fast.py -merge_seqs -i read2_labeled -o read2.fastq

## 2. Remove sequencing primers
    cutadapt -a CTGTCTCTTATACACATCTCCGAGCCCACGAGAC -A CTGTCTCTTATACACATCTGACGCTGCCGACGA -o read1.cut.fastq -p read2.cut.fastq read1.fastq read2.fastq

Let’s take a look at the cutadapt’s report:

    Total read pairs processed:            120,000
      Read 1 with adapter:                  75,198 (62.7%)
      Read 2 with adapter:                  48,817 (40.7%)
    Pairs written (passing filters):       120,000 (100.0%)

About half of Read1 and Read2 sequences contain part of the sequencing primers (or adapter). This means that the length of our targeted amplicon (ITS1 here) is shorter than the read length (300 bp in this example), and the sequencing primer has reached at the other end and start reading the other sequencing primer.

## 3. Pair-end merge
Pair-end merge using PEAR (default setting)
pear -f read1.cut.fastq -r read2.cut.fastq -o merge.pear

Take a look at its report:
    Assembled reads ...................: 113,767 / 120,000 (94.806%)
    Discarded reads ...................: 0 / 120,000 (0.000%)
Not assembled reads ...............: 6,233 / 120,000 (5.194%)

PEAR assembled 94.8% of sequences. PEAR cannot find a good alignment for the other 5.2% sequences.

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

