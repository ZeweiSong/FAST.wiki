add_labels.py

##### Description

Add customized labels to the raw sequencing file. The labeling information will be read through the user-provide mapping file. Style of labels can be Qiime, USEARCH, or both.

* A Qiime style labels will look like:

`SampleA_1423;read_type=R1;`

* A USEARCH style labels will look like:

`barcodelabel=SampleA;count=1423;read_type=R1;`

* A combined labels will look like:

`Sample_A_1423;barcodelabel=SampleA;read_type=R1;`

The `read_type=R1;` in the label is to pair-end merge if necessary. Qiime will use any string before the first "_" as the sample name, and will cut sequence label at the first space. USEARCH/VSEARCH will use "barcodelabel=" as the marker for sample name, it will also cut all labels at the first space.