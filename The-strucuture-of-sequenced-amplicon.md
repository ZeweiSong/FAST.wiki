The primers we used to amplify ITS region, either ITS1 or ITS2, are picked from their adjacent region. For ITS1, we usually use ITS1F (in SSU) and ITS2 (in 5.8S). For ITS2, we usually use 5.8SR (in 5.8S) and ITS4 (in LSU). Here is the roughly position of this primers on the ribosome RNA region:

![](https://s5.postimg.org/a9i8zvqg7/ITS_region.jpg)

For ITS1 region, we will get a bit of SSU at the head, and a bit of 5.8S at the tail.

For ITS2 region, we will get a bit of 5.8S at the head, and a bit of LSU at the tail.

Does this matter?

Let take a look at the frequency of nucleotide from both head and tail using our ITS1 and ITS2 data set.

Here are the FAST commands for getting the frequency of ITS1 data:

    bin/FAST/fast.py -nucl_freq -i merge.pear.its1.assembled.fastq -o merge.pear.head.txt
    bin/FAST/fast.py -nucl_freq -i merge.pear.its1.assembled.fastq -o merge.pear.tail.txt -tail

We can also use [ITXs](http://microbiology.se/software/itsx/) to predict the position of the ITS region in our sequences:

![](https://s5.postimg.org/6ejgb1wo7/Fig_1_ITS1_head_freq.jpg)

So our data have a highly conservative region for the first 67 base pairs, this is the SSU region. ITXs also predicted the same result.

How about the tail of ITS1:

![](https://s5.postimg.org/y363ikjon/Fig_2_ITS1_tail_freq.jpg)

There is also a highly conservative region from the last 49 base pairs (with several SNPs). ITSx again predicted the same result.

Based on this, I think it is better to trim off the 67 bp SSU head, and the 49 bp 5.8S tail from all ITS1 sequences (if we use pair-end merge). And this is what I use in the [example ITS1 pipeline](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS1-Pipeline-Using-Both-Reads).

How about ITS2 region? We are expecting a 5.8S head and a LSU tail from every sequence. But the story is more complex.

Here is the frequency of the fist 150 base pairs of our ITS2 data:

![](https://s5.postimg.org/64bxrpi1z/Fig_3_ITS2_head_freq.jpg)

ITXs predicted that the first 125 bp is 5.8S region, and it is somehow variable. Fortunately, since 5.8S is in between ITS1 and ITS2, it is included in UNITE. So in our [ITS2 pipeline](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS2-Pipeline-Using-Both-Reads), we just trim off the 5.8SR primer.

Another interesting fact is that the full length of 5.8S is about 150 bp. So we almost got the full 5.8S region. 5.8S is a non-coding RNA like SSU and LSU, can we use it to refer phylogeny?

How about the LSU tail?

![](https://s5.postimg.org/x3fsmv4iv/Fig_4_ITS2_tail_freq.jpg)

ITXs predicted that the last 60 bp is LSU, but after 20 bp (the ITS4 primer sequence), it is also very variable. We would like to keep it since this region will contribute to the distinguish of different species. But the drawback is that our lat 60 bp will never align to UNITE, or if it aligned, it is a false alignment since UNITE already trimmed their sequences using ITSx. So my solution in the [ITS2 pipeline](https://github.com/ZeweiSong/FAST/wiki/Fungal-ITS2-Pipeline-Using-Both-Reads) is to chop of the last 60 bp from all sequences. This is not a perfect solution, and it would be really interesting if we can make use of the 5.8S and LSU information.


***

Here is length distribution these conservative region as predicted by ITSx. As you can see, their size are quite constant.

Length distribution of the SSU head in the ITS1 data set:

![](https://s5.postimg.org/4f2ujn2cn/Fig_5_ITS1_SSU_size_distribution.jpg)

Length distribution of the 5.8S tail in the ITS1 data set:

![](https://s5.postimg.org/sk3k1cmnb/Fig_6_ITS1_5_8_S_size_distribution.jpg)

Length distribution of the 5.8S Head in the ITS2 data set:

![](https://s5.postimg.org/gji40mf8n/Fig_7_ITS2_5_8_S_size_distribution.jpg)

Length distribution of the LSU tail in the ITS2 data set:

![](https://s5.postimg.org/5xy8om8x3/Fig_8_ITS2_LSU_size_distribution.jpg)