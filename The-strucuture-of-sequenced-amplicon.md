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