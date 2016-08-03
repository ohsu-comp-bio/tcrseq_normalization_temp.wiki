# TCR Seq Project Overview

## Project Description

We are studying the T-cell repertoires of mice treated with a variety of chemotherapeutic drugs. In order to characterize these repertoires, we are sequencing the CDR3 region of T-cells extracted from blood and tumor samples. Fill out further with information from Dhaarini. The CDR3 region is highly variable, and 

## Overview of Sample Collection and Sequencing

Tumor (both fresh and ffpe) and peripheral blood samples are collected from mice, and genomic DNA is extracted. Prior to sequencing, extracted DNA is subjected to two rounds of PCR:

1. Amplify all CDR3 regions within a sample

     + 30-cycle multiplex PCR reaction
     + 260 primer combinations work to amplify all possible CDR3 sequences 
     + 20 forward primers amplify all possible V regions of CDR3 sequences
     + 13 reverse primers amplify all possible J regions of CDR3 sequences

2. Attach Illumina adaptors and 8-bp sample ID "INDEX" for multiplex sequencing

     + 8-cycle PCR reaction

3. Multiplex sequencing on Illumina Hiseq (version?) machine. 170 samples total.

4. Obtain fastq results from sequencing core and run through computational pipeline.

## Overview of pipeline

1. Review FastQC results and remove offending reads based on [QC metrics](https://ohsu.app.box.com/notes/54445711949).

2. Assemble forward and reverse reads with PEAR, remove poorly assembled reads based on [QC metrics](https://ohsu.app.box.com/notes/54445711949).

3. Count spiked reads using pattern-matching and 9-bp (total spikes) and 25-bp (unique spikes) pattern lengths.

4. Use read IDs from 9-bp spike count to remove spiked reads from fastq files.

5. Align reads to reference V, D, and J genes of T-cells using [MiXCR](http://mixcr.readthedocs.io/en/latest/align.html).

6. Extract CDR3 regions from gene alignments and assemble table of clones for each sample using [MiXCR](http://mixcr.readthedocs.io/en/latest/assemble.html).

7. Export table of CDR33 AA sequences, V and J regions, counts, percents, and more using [MiXCR](http://mixcr.readthedocs.io/en/latest/export.html).

8. Calculate scaling factor based on amplification bias and apply to spike counts for each sample.

     + Currently using [outdated](https://github.com/ohsu-computational-biology/tcr_sequencing_tools/blob/master/normalize/calculate.scaling.factor.R) method
     + Need to implement [new](https://ohsu.app.box.com/files/0/f/7119434441/1/f_63658003889) method

9. Aggregate QC data for each tool

10. Compute repertoire metrics, such as Shannon Entropy, clonality, max clone count, etc.

## Identified Sources of Variation

1. ei - amplification bias; expect a given sample to have variable final spike counts, even though initial counts are equal
     + What influence does each primer (or primer pair) have on amplification of spikes in PCR1?
     + What are the expected counts for a spike, given its primer pair?

2. gi - DNA concentration bias; expect a spike to have similar counts across all samples
     + What influence do varying concentrations of T-Cell DNA have on spike amplification?
     + Does absolute T-Cell concentration matter, or only the concentration of clonotypes that amplify a particular primer pair?

3. ni - noise
     + What noise is introduced by sample variation?

## Potential models for expected spike and clonotype counts
+ spike: f(k, ei, gi, ni) = spike count     (where k is spike concentration)
+ clonotype: f(ci, ei, ni) = clonotype count    (where ci is initial clonotype count)

