This is a typical FAST pipeline that can process raw FASTQ file into a rarefied OTU table, along with taxonomic information and detail structure within each OTU (I'll explain this later).

To begin with, I recommend you to read [this page](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder) about setting up the working environment first. There is an example data set that you can download for this pipeline (https://github.com/ZeweiSong/FAST_example/releases). If you following the [instruction](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder), you should have a working folder with everything all set for the commands in this page.

I should point out that this is an demonstration pipeline to get people familiar with the workflow. The FAST package is very flexible to adapt to other program and help the users to form their own pipeline.

For all FAST command, you can get help by using `-h` following the specific function. For example:

    bin/FAST/fast.py -generate_mapping -h

I've saved all command line in this pipeline in a single batch file `example_pipeline.sh`. You can find the file if you've already download the FAST package into the bin folder. Move that file into the working folder and run it will run the entire process in this page:

    mv bin/FAST/example_pipeline.sh ./
    ./example_pipeline.sh

However, I highly recommend you to avoid using `example_pipeline.sh` for the first time, and go over every command one at a time.

## 1. Quality Control

Let go to our working folder and take a look:

    cd ~/data_set
    ls -hl

You should have a similar content like [this](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder#7-clean-up)

All of our raw R1 FASTQ files (forward read on Illumia machine) are now in the `read1` folder. Let us generate a mapping file:

    bin/FAST/fast.py -generate_mapping -i read1

Take a look at the mapping file (by default it will be `mapping.txt`). The sample name is recognize by the first "_" (which means underscore should not be used to name your samples). This is the exactly same style used by QIIME.

Now we can rename all sequences with their corresponding sample name and a serial number:

    bin/FAST/fast.py -add_labels -m mapping.txt -i read1 -o read1_labeled -t 4

`-t` sets the number of CPU to be used, usually it is 4 for an Intel i5 or i7 CPU.

Merge all labeled sequences into a single FASTQ file:

    bin/FAST/fast.py -merge_seqs -i read1_labeled -o raw.fastq

Use cutadapt to remove PCR primers:
    
    bin/cutadapt raw.fastq -a GCATCGATGAAGAACGCAGC -g CTTGGTCATTTAGAGGAAGTAA -o raw.cut.fastq --time=2

The 3' and 5' primers are specified using the -a and -g option, respectively. Remember to ask your sequencing facilities for the right primer sequences. The 3' primer need to be reverse compliment. The primers used here as example are ITS1F and ITS2 (which amplify the ITS1 region). `--time=2` tell cutadapt to check both primers, otherwise it will only check the one.

Filer sequences by max number of expected errors.

    bin/vsearch --fastq_filter raw.cut.fastq --fastq_maxee 1 --fastaout raw.cut.trim.fasta --fasta_width 0

Although we do not use UEASRCH, its document on [fastq_filter](http://www.drive5.com/usearch/manual/cmd_fastq_filter.html) is a good reference for expected errors.

We further clean our data by getting rid of sequences with ambiguous base and homopolyers longer than 9 bases (not include 9).

    bin/FAST/fast.py -filter_seqs -i raw.cut.trim.fasta -o raw.cut.trim.N0.homop9.fasta -maxN 0 -maxhomop 9

After filtering, let's get a report on the data:

    bin/FAST/fast.py -stat_seqs -i raw.cut.trim.N0.homop9.fasta -o qc_report.txt

Based on the length distribution in the report, we can pick a length to truncate our sequences. Since current read length of Illumina can not cover all fungal species, truncating to a fixed length is often a better choice. For the example data set, cut at the length of 200 bp will keep ~80% sequences.

    bin/FAST/fast.py -truncate_seqs -i raw.cut.trim.N0.homop9.fasta -l 200 -o raw.qc.L200.fasta

## 2. OTU Clustering

With the cleaned data in a single FASTA file, we will dereplicate it. Dereplication will collapse identical sequences together in order to reduce to burden for OTU clustering. It is equivalent to a de novo OTU clustering at the similarity of 100%.

    bin/FAST/fast.py -dereplicate -i raw.qc.L200.fasta -o raw.qc.derep -t 4

Two files will be generated:

* `raw.qc.derep.txt` is an OTU map in which each line contains the name of samples that have identical sequences. This map is in the same style as used by QIIME. Remember the dereplication is equivalent to a de novo OTU clustering at the simialrity of 100%.
* `raw.qc.derep.fasta` is the dereplicated FASTA file, in which all sequences are unique.

These two files together contains the exactly same information as the cleaned raw data `raw.qc.L200.fasta`. But sometimes it is hard to keep track of both. That is why at the end of this pipeline, I merged the OTU map and FASTA file into a single FAST map. But at this point, we will still use two file separately.

Singletons are highly possible to be artifacts, and getting rid of them will future reduce the file size:

    bin/FAST/fast.py -filter_otu_map -i raw.qc.derep.txt -o raw.qc.derep.size2.txt -min_size 2

Generate the corresponding FASTA file based on the new OTU map:

    bin/FAST/fast.py -pick_seqs -i raw.qc.derep.fasta -map raw.qc.derep.size2.txt -o raw.qc.derep.size2.fasta -sizeout

Here the `-sizeout` option will add a size annotation to each sequence (`;size=XXX`). This is require by USEARCH for chimera checking and OTU clustering.

_This is the point where you can stop FAST pipeline and plug the two files into QIIME._

Remove chimeras by using the data itself as the reference.

    bin/vsearch --uchime_denovo raw.qc.derep.size2.fasta --nonchimeras raw.qc.derep.size2.uchime.fasta --sizeout --fasta_width 0

Use the single-pass, greedy star-clustering method in VSEARCH, `-id` sets the similarity to 97%:

    bin/vsearch --cluster_size raw.qc.derep.size2.uchime.fasta --centroids raw.qc.vsearch.fasta --fasta_width 0 -id 0.97 --sizein --uc raw.qc.uc.txt --threads 4

VSEARCH does not output OTU map, so we will use its UC style output to generate one:

    bin/FAST/fast.py -parse_uc_cluster -i raw.qc.uc.txt -o raw.qc.vsearch.txt

We now have two sets of OTU maps with their corresponding sequences:

Dereplicate map:
* `raw.qc.derep.size2.txt`
* `raw.qc.derep.size2.uchime.fasta`

OTU map:
* `raw.qc.vsearch.txt`
* `raw.qc.vsearch.fasta`

OTU map and its sequences contains information on how those dereplicated sequences cluster together. While Dereplicate map and its sequences contains information on the abundance (count) of each OTU in every sample. Combining them together will give us the OTU table.

In FAST pipeline, I used a new style to combine OTU map and sequences into a single file. It is in JSON format that can be readily read into a Python dictionary. I'll have a page explaining this later.

Combine the Dereplicate map and sequences:

    bin/FAST/fast.py -generate_fast_map -map raw.qc.derep.size2.txt -seq raw.qc.derep.size2.uchime.fasta -o fast.derep.txt -derep

Combine the OTU map and sequences:

    bin/FAST/fast.py -generate_fast_map -map raw.qc.vsearch.txt -seq raw.qc.vsearch.fasta -o fast.otu.txt -otu

Combine to FAST derep map and OTU map into a single hybrid:

    bin/FAST/fast.py -combine_fast_map -derep_map fast.derep.txt -otu_map fast.otu.txt -o fast.hybrid.txt

Rename the OTUs, so them will start with `OTU_`:

    bin/FAST/fast.py -rename_otu_map -fast_map fast.hybrid.txt -o fast.hybrid.otu.txt

Generate the OTU table from the FAST hybrid map, along with the representative sequences:

    bin/FAST/fast.py -make_otu_table -fast_map fast.hybrid.otu.txt -o otu_table.txt -rep rep_seq.fasta

Let's take a look at the sequencing depth and OTU count for each sample:

    bin/FAST/fast.py -summary_otu_table -otu otu_table.txt -o otu_report.txt

Open the text file `otu_report.txt` for a summary of your OTU table.

Usually people will then rarefy the OTU table down to a certain depth (usually the lowest depth). In this pipeline, the rarefaction can be iterated multiple times for each sample, and the sample with medium OTU richness will be picked to include in the final OTU table. Rarefy the OTU table to certain depth with 1,000 iterations:

    bin/FAST/fast.py -rarefy_otu_table -otu otu_table.txt -o otu.table.rare.txt -d 3000 -iter 1000 -t 4

## 3. Taxonomic Assignment

We can now BLAST the representative sequences against the [UNITE database](https://github.com/ZeweiSong/FAST/wiki/Setup-the-working-folder#5-unite-database) we built.

    blastn -db database/unite_filter -query rep_seq.fasta -max_target_seqs 1 -outfmt "6 qseqid stitle qlen length pident evalue" -out taxonomy_blast.txt

We then map the record to our OTU table, this could also be done using EXCEL or any method you prefer:

    bin/FAST/fast.py -assign_taxonomy -otu otu_table.rare.txt -tax taxonomy_blast.txt -o otu_table.rare.tax.txt

Notice that I output some match score along with the taxa information. This will be helpful as a reference of assignment quality, but it will depend on the user to determine whether or not an OTU should be removed.

## 4. Structure of single OTU

One information the FAST map keeps is the sample distribution in each dereplicate unit. This is useful for us to further break up a single OTU and take a look the abundance of its dereplciate sequnces in all samples.

    bin/FAST/fast.py -otu_deconstruct -map fast.hybrid.otu.txt -o otu_deconstruct

This command will generate many test file, each corresponding to a single OTU. within each file, you will see the abundance of all dereplicate unit in all samples along with their sequences. One of our data set suggest that some of the dereplciate unit represent different strains that differ in a single SNP, so taking a look at the detail structure of an OTU will provide us with additional information. I'll put up a page explaining this later.