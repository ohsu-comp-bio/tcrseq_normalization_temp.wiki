## 20 July, 2016
[Issue #7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): Amplification Bias
- Over-represented spikes were 13-1, 13-2, and 13-3
  + Check sequence similarity
  + Reduce concentration in future runs
- Need to check under-represented as well
- Repeat analysis for J's
- Compare with chi-squared values and regression values

[Issue #7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): 2 CT Range in spike counts
- Total Read count trend was the same
- Compare to DNA concentration after PCR
- Is trend the same in other samples that aren't solely spikes?

[Issue # 7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): Reads in spike-only samples
- Not likely to be from p14
- How many remain when both spikes are removed
- Establish baseline of spike barcodes in non-spike sequences




## 13 July 2016

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11): BWA-MEM Alignment

- Use to check the quality of MiXCR alignments (mainly to check if we get hits from other region of the mouse genome   

- Do reads align to random genes in mouse genome, to nothing in the mouse genome (primer-dimers or fish?!), or to VDJ genes)?

 + WH: Align reads from DNA160609LC batch

 + Utilize Kraken (metagenomics tool) if we have large amounts of reads that don’t align to mouse at all

- WH to meet with JL and JB on Monday 7/18 to discuss implementation


[Issue #7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): Spike counts – are these being mis-counted?

- We use the spike barcode to count them, but if V/J primers are mis-priming the spikes, we could have incorrect counts. Example: V1 primes the spike for V5 very well. The counts for all V1 spikes will be lowered and the counts for all V5 spikes will be increased.

- Discussion of possible areas of problems and/or troubleshooting

  + Perform PCR in sub-pools? Are there certain V’s that don’t play nicely with one another and that can’t be in the same reaction together? Split into two groups of V’s with all the J’s and run 2 PCRs and combine the product for the 2nd stage PCR.

  + Utilize molecular inversion probes instead of multiplex primers. (like Brian O’Roak)
		Possibility of funding – Julja has info

[Issue # 7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): 2 CT range of spike counts between samples (for spike-only samples).  
- Effect of old PCR machine?  
- Ask Bob to check cluster density values.  
- Send Tomi data to check Bob’s equivolume Vs equimolar data.  
- WH to determine total read counts from these samples, to see if trend is the same  
		
[Issue # 7](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/7): We have reads in spike-only samples after we run the remove.spikes program  
- Are they from the p14 contamination? WH  
- What proportion of total reads are they? (1% of total reads = 10% of the error rate?) WH  


## 6 July 2016

General:
- PL out next two sessions
--- DM will scribe
--- JB will lead meetings

- Sample description file
--- DM will reformat columns to clarify
--- WH will upload into Box or GitHub.  Please overwrite [this file](https://ohsu.app.box.com/files/0/f/8485211449/1/f_71108197885)

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Presence of particular primer combination in all samples suggests contamination; see [report](https://github.com/ohsu-computational-biology/tcrseq_normalization/blob/wes/reports/V13-3_J2-4_Investigation.pdf).  DM will modify her sample preparation technique.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  WH recommends escalating priority of external validation of MiXCR's functionality.  WH to assemble approach plan & document:  what tests are we performing, what metrics will be used to assess results, etc.  WH will present to group, get OK, then execute.

[Issue #8](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/8):  BD, JB, and WH to follow up offline regarding primer independence.  Discuss both stepwise regression as a method, as well as particular implementation details.

DM beginning primer iteration process.  Samples should be submitted to Core within next few days.

## 22 June 2016

[Issue #15](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/15):  WH upgraded us to version 1.7.4.  Probably appears to be persisting.  WH filling out bug report.  For now, workaround is to rerun the tool.

WH meeting with John Letaw regarding Galaxy on ExaCloud.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  DM uploaded the [specimen identification file}(https://ohsu.app.box.com/files/0/f/8485211449/1/f_71108197885).  DM to add column with explanation about sample composition.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  WH analysis (NEED LINK) identifying a particular primer pair (V13-3 and J2-4) appearing in all samples (including the "pure water" samples).

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Spikes are appearing in all samples, even in the "pure water" samples.  Are there issues on the "wet bench" end of things, on the "bioinformatics" end of things, or both?  WH to test functioning of spike identification tool, time permitting.

[Issue #8](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/8):  Teams will discuss results at next meeting (29 June).    

General:  WH to complete runs of new samples for DM (per LC's request).

## 15 June 2016

[Issue #15](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/15):  Checked status, version 1.7.4 not yet released.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  WH has plans to meet with John Letaw, regarding using BWA-MEM.  We'll compare the alignments generated from BWA-MEM with those produced by MiXCR.  Results used for cross-validation of MiXCR.

General:  New batch of samples being processed by Core.  Expect data available any day now.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Explored effects of proposed QC checks below.  See WH's report [here](https://github.com/ohsu-computational-biology/tcrseq_normalization/blob/wes/reports/alignment_length.pdf).  Some remarks:
- There's a tension between this fact in the report:  "At this point, we have flagged 20.6% of our reads as “bad”, and 79.4% of our reads as good. In comparison, looking at only our alignments that successfully assemble to clones, we’ve flagged 0% of our reads as bad and 100% of our reads as good (Although there is actually 1 read that is still considered bad, but I rounded the percents to 2 decimal places)."  (page 3), and the plot shown in "Equiv_151124 Distribution of V and J Alignment Lengths"
- Are the QC metrics proposed below adequate or correct?

DM to make table showing expected lengths (or min/maxes) of regions.  This table could be used to create some QC tests.

[Issue #8](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/8):  Teams on-track to perform comparison of findings at end-of-June / beginning-of-July.  Continue with BD and TS taking lead on chi-squared approach, WH and JB on regression approach.  

## 8 June 2016

[Issue #15](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/15):  Checked status, version 1.7.4 not yet released.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Discussed alternatives to MiXCR.  Results [here](https://ohsu.app.box.com/files/0/f/7119434441/1/f_69120313897).

General:  New batch of samples being processed by Core.  Expect data available week of 13 June.  Very interested in how new results stack up against previous results (across all metrics).

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Reviewed some of the alignment pretty-prints.  Discussed possibility of off-target amplification, after inspecting alignments - based on our sample seems quite possible.  Identified two possible QC metrics for identifying off-target amplification:

1. Flag all reads for possible off-target amplification where the length, in bases, from the beginning of the V-region to the end of the J-region, falls below 170 or is above 240.
2. Unflag all reads flagged by (1) where V-region alignment is 30 or more bases long

(These would need refinement, of course!)

As additional QC metric, discussed use of bucketed histogram for understanding alignment lengths for V-regions and J-regions.  

[Issue #8](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/8):  Teams on-track to perform comparison of findings at end-of-June / beginning-of-July.  Continue with BD and TS taking lead on chi-squared approach, WH and JB on regression approach.  

General:  Continually update GitHub with results.  "If it doesn't exist here, it doesn't exist."



## 1 June 2016

[Issue #15](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/15):  per MiXCR development team, bug should be fixed and released in MiXCR 1.7.4, likely week of 6 June.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  WH to spend ~1-2 hours cataloguing possible MiXCR alternatives.  Noted that any new piece of software will need to be validated, just as MiXCR is getting validated now.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  WH reran analysis of MiXCR results on final equivolume sample <<<ADD LINK>>>.  Results consistent with previous results, with the additional observation that 160107 equivolume was arguably the worst of the lot.  

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  DM continuing to work on sample prep for new batch.  Expects to deliver to Core ~8 June.  DM shared initial PCR results with us and discussed, in light of email from MiXCR developers.  Use of ClonTech kit discussed, but too complex to merit additional attention until we get results from new batch.

[Issue #11](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/11):  Possibly do metagenomic analysis to confirm results from MiXCR developer team (Carp!?)  Wait until we get results back from the new batch.

[Issue #9](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/9):  WH finishing up script for extracting readIDs from reads with pseudogenes.  Will continue to work on.

Multiple Issues:  WH to add README file to [uploaded pretty prints of alignments](https://ohsu.box.com/s/j4g7ttsgz9jnv1v04a09d5jtlhd6wcal).

General:  Reviewed and discussed alignment pretty prints.  JB noted that Black Six is the mouse reference genome.  We're using a different strain <<<ADD STRAIN>>>.  Could gene regions differ between strains?  Use UCSD's BLAT tool on a couple reads and see if anything is revealed.

[Issue #8](https://github.com/ohsu-computational-biology/tcrseq_normalization/issues/8):  Target comparison of findings at end-of-June / beginning-of-July.  Continue with BD and TS taking lead on chi-squared approach, WH and JB on regression approach.  

General:  Continually update GitHub with results.  "If it doesn't exist here, it doesn't exist."







