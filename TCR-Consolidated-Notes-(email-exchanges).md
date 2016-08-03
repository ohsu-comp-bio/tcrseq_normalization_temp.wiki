# TCR Consolidated Notes (from email exchanges):

## Preliminary Question-Answers:
TS:  

1. Wouldn't you expect the normalization to be sample specific? Or, does sample mean something different here? I ask because at Analysis point 1, there are 3 samples, while at Analysis point 2, there is no mention of samples.  Further, at point 3 of the Analysis, spike counts are summed across samples, to compute the scaling factor.  My naive understanding is that you are adding the spikes to a sample, and then want to use their counts to adjust counts of clonotypes in that sample. Am I missing something?  In 4 the clonotype counts (no reference to samples) are scaled by factors computed from summing 3 sets of sample spike counts. That seems odd to me. 

2. Why wouldn't you do the obvious, simple thing of scaling clonotype counts in a sample by something proportional to the reciprocal of the proportion of reads in that sample of the corresponding spike.
Example. Assuming there are only 4 primer pairs at point 1 of the Analysis, then sample 1 V1J1 spike gets 400/1450 of the total reads for spikes, so we should scale the count for a clonotype with the primer pair V1J1 by Nx1450/400, for a suitable N. Unless I am misreading it, this seems pretty much what they say on p.5 of Carlson et al (2013), under "Computational adjustments to normalize amplification bias".

BG: My understanding is that spikes were primarily introduced to control for amplification bias primarily within a sample and the adjustments to the clonotype counts were going to be done accordingly. The expectation was that spike counts wouldn't change much across samples- and this is perhaps why they were averaged across samples in the preliminary analysis. But when I look at the data, I realized that it wasn't the case (there were many zeros as well as thousands for one particular spike and primer combination). This variation might have two causes: 1) The spike concentrations were too low to begin with causing a resolution problem. The experimental error probably was a major fraction of the observed value for most of the spike counts. Experimental wisdom (Bob :) ) says that at least 1% of the DNA must be spikes but the actual values were substantially lower. 2) Because of the exponential nature of the PCR, particularly highly present clonotypes within a sample might depress the counts of the corresponding spikes through primer competition. I defined this variation as gi (gi: this variation is caused by the competition between clonotypes and spikes for the primer pair i). In other words in addition to the factors that Pingping mentioned, we might also need to account for the # of competing clonotype molecules per spike - which may be challenging. Although this competition makes intuitive sense and there is some supporting evidence in the data , we are not sure if this competition is real or not. We will try to understand better with the control experiments. Both resolution and competition problems, we thought, should be mitigated to a certain extent by increasing spike concentrations. (TS: After a quick look at the 15 scatter plots, I saw mainly positive association, as one might expect in the absence of primer competition. I'm not sure how solid this conclusion is, but I don't see the negative association that Burcu's gi theory might predict. Of course I may be wrong here. (Note: The plots were based on FFPE samples))

TS: I'll call "biostats_normalization_work_request.pdf" the WR (Work Request), and I have Dhaarini's .ppt "Murugan_BiostatMeeting_032816.pptx" which I'll call MB.

1. In the explanation of PCR1 and PCR2 in MB, we see 20 V-specific primers in red, and 13 J-specific in dark blue on p.9. On the next page we see that these are used together with a light blue segment at each end? What is that? Looking at the paper by Carlson et al, it might be a universal primer, possibly plus a template specific barcode. I presume that in PCR2 on p.10, the orange ends are the Illumina sequencing primers. Is the purple segment labelled INDEX the local analogue of Carlson's template specific barcode? How many cycles for each PCR?

 DM: The light blue overhangs that you are referring to are primer binding sites for the second stage PCR. The orange ends in eth PCR2 are illumine adaptors (universal adaptor (forward) and index adaptor (reverse)) not the sequencing primers. The purple segment is the 8bp index that is present in the illumine index adaptor.
Carlson's template specific barcode are totally different. They are present in the synthetic templates that we spike in and not in primers. I can explain it to you better in the skype discussion.

2. What is a batch? I see the term "sequencing batch" used in the WR. In MB there is reference to "Up to 170 samples per lane". Is that it? And are there other kinds of "batches" in these data? I might guess that the multiplex PCRs are all taking place in a well of a 96 or 384 well plate, with each well having one sample plus the mix of primers. If so, isn't this a kind of batch at that point? I guess it depends on how all these multiplex PCRs are carried out.   

 DM: Yes, sequencing batch in the WR is same as the "170 samples per lane" - batch in MB. Multiplex PCRs were carried out in a 96 well plate. So two PCR plates per batch at this point. We did not control the PCR batch effect until now - which we will, starting from our next batches.

3. What metadata do you have on each sample? From Ping's email below, I see reference to sample type, sample tcrDNA concentration, batch, and # final spiked-in molecules in each sample.  Is that all? For example, if well/plate is relevant to the multiplex PCR, do you have this information? 

 DM: No, we do not have the well/plate information for the multiplex PCR. Our batches are only referring to the ~170 samples in sequencing batches.

4. Do you know/care how these factors affect clonotype counts? For example, Ping mentions below having clonotype counts "adjusted" for sample type. Is that what you want to do: bring counts from blood, FFPE etc all back to some common reference, rather than keeping them as separate measurements, perhaps to be compared?

 DM: No we do not want to compare different sample types. But we want to compare blood from different batches, FFPE tumor/fresh tumor from different batches.

5. What are some of the goals of these studies? To answer this, assume for the moment that you have perfect quantification of clonotypes. From MB, I see that you will calculate: number of uniques, Shannon diversity index, maximal clonal frequency, and clonal index. Is that all?

 DM: Yes. We also want to do clonotype overlap analysis. For eg. Between blood and tumor from the same mouse. VJ usage - before and after treatment. Tracking of clones in the future in relevant models.

6. Suppose that we have a set if samples for which the %TCR is identical, say CD8 with 100%. And that all the spikes are in there with the same concentration, which I understand is your practice. I think a useful number to know will be the expected count for each spike (in the absence of amplification bias). To get this we can and should pool data across spikes. For example, one might think that the maximum spike count is the one that was amplified at closest to full efficiency, and so might be a useful guide to the expected count, but maxima can be maxima by chance alone, so I'd prefer a different approach. In part it will depend on what data we have in front of us when we seek to estimate this quantity. For example, if we have a mix of %TCRs, we are close to having a dilution series, which could help a lot.

 DM: We are planning some control run with known % of TCR and TCR sequence along with spike to fix this issue.

7. In studies like this, I like to see negative controls (which we have: the spikes), positive controls (see below) and replicates. I'd be interested in your comments on the last two, as they can help us assess the efficacy of any normalization, in the spirit of slide 15 of MB, not just with spiked reads, but with normalized clonotype counts.

 DM: All these will be run in our next control run and we would decide what negative, positive controls should be used in all the future runs. We have replicate data in our preliminary results.

TS: (Summarizing questions and answers after the skype meeting) 

1. I'm embarrassed to ask Dhaarini to go over her slides once again, but it seems inevitable. In particular, I'd like to hear her explain the library preparation and the design of the synthetic templates to me.

 Q1. We began with Dhaarini explaining the library preparation and the design of the synthetic templates. 
 A1. That was very clear: 30 cycles for PCR 1, to amplify the VDJ regions, and 8 cycles for the Illumina sequencing.

2. I'd also like to hear about the plot on p.15 of her slides headed "Amplification bias". Is the histogram based on the total number of reads in one sample for each of the 260 spikes? Or, is it aggregated across multiple samples? Also, why are the forward counts so much smaller than the backward counts? Comment. In future plots like those on p.15 would be easier to look at if the scale was log(count+1). 

 Q2. Then we turned to the plot on p.15 of Dhaarini's slides. 
 A2. These panels were all for one sample, which shows the dramatic extent of the bias. 

 I don't remember if anyone explained why the forward counts so much smaller than the backward counts. The answer?

 DM: The length of the spikes are all 200 bp. The barcodes are not exactly in the center of 200 bp as the V gene is longer than the J gene (the structure of each spike is: V gene---barcode ----J gene). Therefore they are very near to the reverse primer. Each sequencing read length is 150 bp forward and reverse. So the forward read can easily miss the barcodes in the spike. Whereas all reverse reads will definitely have the barcodes in them. However, we have overcome this problem by merging the forward and reverse reads using a software tool before we count for spikes. So this difference in spike counts between forward and reverse reads is no more a problem now.

3. Burcu commented about the possibility of primer competition affecting the spike counts. 
Could this be examined as follows. Take a set of samples (as many as possible) done under a common spike protocol. Select one of the 260 primer pairs. Then plot the total number of reads (spike count) for that primer pair on one axis and the total number reads for clonotypes with that primer pair on the other, one point for each sample. If there is indeed competition, we'd expect a negative association to be evident in this plot: the more reads that are soaked up by clonotypes with a given primer pair, the fewer there are for the spikes with that primer pair. 

 Q3. Burcu had commented about the possibility of primer competition affecting the spike counts.
 A3. Just before the skype, Wesley provided 15 scatter plots of log(Summed Clonotype Counts + 1)  vs log(25−bp counts + 1), most of which showed a mild to pronounced positive association, rather than a negative one, though in some cases there were lots of zeros. We concluded that the phenomenon Burcu raised was probably not universal, but still may exist, see 6 below.

 WH: I’ll be producing some more plots today/tomorrow to upload to box so we can look at them across the batch. I was mistaken in that the samples are actually largely FFPE tumor. I’ll be sure to split the plots by treatment for these, so that we can be sure about any negative correlation, or lack there of.

4. Do you have data on spike and clonotype counts available to use for alternative normalizations, which also have information permitting an assessment of whether a new normalization is better than the current one? I know you are considering some sort of experiment with varying concentrations of spikes, clonotypes etc, but I'd be in interested in trying to do better with your current data, but need to know whether you could tell whether a new approach is better or not.

 Q4/A4. There is data on spike and clonotype counts available to use for alternative normalizations, namely, the 169 blood samples Wesley used for the plots just mentioned. We (Ping) can get to work on those when we have some ideas. As for assessing the value of the normalization, or comparing two or more approaches, nothing very concrete emerged apart from looking at clonotype number, diversity and abundance of the most populous one. 

 WH: What I gathered from assessing normalization techniques: 
  1. We have different treatments with expected effects on diversity, total count, etc. (Dhaarini will know more) Normalization should recapitulate these.
  2. For two batches, samples are divided into replicate pairs, replicates should be more similar post-normalization

5. Could we have a table of spike counts where the 260 rows are labelled by primer-pairs, and the columns by (similar) experiments (cf 4 above). 

 Q5/A5. It seemed like table of spike counts where the 260 rows are labelled by primer-pairs, and the columns by 169 similar experiments (cf 4 above) could become available for more or less immediate use.

 WH: I should be able to get this to you fairly soon. When you say 169 similar experiments, you just mean each sample from a given batch, correct? So a matrix with primer-pairs as rows and samples as columns with each cell being the corresponding spike count?

6. The experiment(s) mentioned by Burcu: to be discussed.

 Q6. The experiment(s) mentioned by Burcu were presented, but fuller discussion was held over until I/we could go over them carefully. See below.

7. How can we get a fix on the expected number of reads for a given spike (primer-pair) in the absence of amplification bias?

 Q7. Getting a fix on the expected number of reads for a given spike (primer-pair) in the absence of amplification bias. 
A7. I could not see how to get an absolute answer, but commented that we could take the abundances illustrated in Dhaarini's plots on p.15 of her slides, and use the median or 3rd quartile as a reference value. This could serve the purpose within experiments, and deal with amplification bias there, but still leave a need for further normalization across experiments. At or around this point, I commented that there may well a need for two rounds of normalization: one to deal with amplification bias, which might be within experiment, and another across experiments. Time will tell. Obviously, we are trying to deal with the amp bias first. 

 WH: We had mentioned iterating our initial primer concentrations to converge on a final abundance post-amplification with little variation between primer pairs. I think this coupled with using the median/3rd quartile as a reference could be ideal.

8. Are the spike counts presented to illustrate the current procedure in the document I've called WR real (400, 1000, 25, 750, 0, 300...) or made up? 

9. Was there any reason why the CDR3 AA sequences (ARKLIM, etc) in 2b of WR differ from those in 4a (ABCDEF...)?
B?  I'm guessing this is all made up/illustrative, but want to be sure. 

 A9. I didn't hear an answer to this, but I think it is yes, made up/illustrative. 

10. Are any adjustments made for the varying sequence library sizes (coverage depth) across samples?  

 A10. This is intended in the future. 

11. Consider developing a simulation model for generating count data exhibiting the features we notice  in the data that need to be dealt with. That way in silico experiments can be conducted and analysed. 
It could start off pretty simple, but as time goes on, bells and whistles can be added as various 
phenomena come to light, such as Burcu's gi for competition. General principle: if we can't put something in the simulation model, it can be hard to know it has been dealt with in the real data. 
Important point: this is in addition to, not instead of positive controls. I like simulations but I 
like reality even more.

 Q11. Consider developing a simulation model for generating count data exhibiting the features we notice in the data that need to be dealt with.
 A11. Unanimously agreed by Ping!

## Experiments:

TS: One important thing to mention early on is evaluation of any normalization method. I typically think of normalization as trying to achieve one of two things: reduce bias without adding too greatly to variability, or reduce variability without adding too much bias, either way trying to come out ahead on some measure such as (but not necessarily) mean square error. We can often see that we have reduced variability by making replicates look more similar, but it's usually harder to check that this is not done at the expense of signal. So I'm inquiring whether you have positive controls (such as a dilution series for some known clonotype) or something analogous, that can be used to gauge how well a (sample specific) normalization is doing. Or, if not that, how will you judge how well we're doing? 

TS: Please don't spend a lot of time on the pile of papers about methods we've used with some success in other contexts (unless you are generally curious), until such time as it becomes apparent that those methods (based on factor analysis or generalized least squares) might help in this context. It is not obvious to me so far that this is the case. However, you will see a lot of stuff there about negative controls (which includes your spikes) and positive controls (as in my comment above), which will show how we think about these issues.

PL: Please let's spend the time we need to intelligently design these control experiments.  No contractor would begin construction of a house without sound, well-thought-out blueprints.  Similarly, let us thoroughly understand the work before we begin mixing chemicals.  

For each Proposed Experiment, let us reason through (and document!) possible outcomes and the MEANING of each outcome, before we hit the wet bench.  To put it another way, let's work "backwards":  First ask:  what question are we answering, and what plots will answer those questions?  THEN ask:  what must our data look like to generate those plots?  FINALLY ask:  what experiments will generate that data for us?  

We should know how to interpret the data BEFORE it goes in for PCR and sequencing.  

WH: We may want to re-evaluate Proposed Experiment 2 from the control run (500ng DNA with C1-C5 spikes). As Julja mentioned, there is no way to put in a single spike concentration and achieve spikes as 1% of reads in all samples, due to the variability in T-cell content. I still feel that we need to find some way to a priori determine approximate T-cell concentration in each sample and then adjust our spike concentration accordingly.

If we can get an approximation of the T-cell amount in each sample prior to PCR, that would be phenomenal, because then we could put in differing amounts of spikes in to each one and be able to achieve spikes as ~1% of reads in all samples. 

DM: There is no way to have 150,000 T cells in one sample. The maximum number of T cells that can be present in mouse blood is 1.79 million in 1 ml. 
We use only 100 ul of blood – so 179,000 T cells. From this we elute DNA in 100 ul, from which only 10ul is used for PCR. So 17900 cells maximum in one PCR reaction for BLOOD.
So BLOOD is where T cells are in high numbers, may be next to thymus or lymph nodes. In other tissues only a fraction of these T cells from blood infiltrates and proliferates if necessary. 0 to 15% of T cells is the infiltration percentage in the entire tumor observed in human ovarian cancer. We use only 400 ng of DNA from tumor tissue – not the entire tumor. Anyway, my point is, in tumors the T cells should be definitely lower than the blood number (17900).
 
Also, I think this way we can approximate the number of T cells in blood and tumor – but knowing the exact number of T cells before we start is not possible for our assays. This is why I think estimating the number of T cells post sequencing may be important.

TS: Suppose that we have a set if samples for which the %TCR is identical, say CD8 with 100%. And that all the spikes are in there with the same concentration, which I understand is your practice. I think a useful number to know will be the expected count for each spike (in the absence of amplification bias). To get this we can and should pool data across spikes. For example, one might think that the maximum spike count is the one that was amplified at closest to full efficiency, and so might be a useful guide to the expected count, but maxima can be maxima by chance alone, so I'd prefer a different approach. In part it will depend on what data we have in front of us when we seek to estimate this quantity. For example, if we have a mix of %TCRs, we are close to having a dilution series, which could help a lot. (DM: We are planning some control run with known % of TCR and TCR sequence along with spike to fix this issue.)

In studies like this, I like to see negative controls (which we have: the spikes), positive controls (see below) and replicates. I'd be interested in your comments on the last two, as they can help us assess the efficacy of any normalization, in the spirit of slide 15 of MB, not just with spiked reads, but with normalized clonotype counts. (DM: All these will be run in our next control run and we would decide what negative, positive controls should be used in all the future runs. We have replicate data in our preliminary results.)

TS: Let me now turn to the document "TCR Sequencing Analysis - Proposed Control Experiments."

I definitely like the planned experiments, and think they will help a lot. Here are some questions and comments.

1. Determine the optimal spike concentration so that the spikes comprise ~1% of total reads. 

 Comments. 

 First, where does the target 1% come from? What is its basis? Do we really know we can't solve this problem with <1%?
In what sense is the word "optimal" being used? Are you suggesting that there is a percent value, and that less than or more than this percent will be worse in some sense than exactly at that percent? If so, please clarify. To me it seems that more spikes is better, until they start being a sizable proportion of the total reads, but a few percent is not in my view Sizable.

 WH: The director of our sequencing core suggested that we would like to see around this number in order to be confident in any trends that we see in the final counts. Any less than that and the experimental error in say pipetting equal amounts in the initial reaction mixture, random sequencing error where 1 set of spikes just happens to be read more than another, etc. could actually be the cause of the variation (as far as I know). In response to not wanting more than that, I think it’s just to devote as many reads as possible to the clonotypes.

 Second, how does the percent spikes sequenced vary across the 169 blood samples used above? A plot of 169 percents please. 

 WH: We have two batches that we’re fairly confident in the spike values, and a third less-so. I’ll create plots for all three, and will also subset them by sample type.

 Third, how is 1.c.i.1 (see document) a problem? 

 WH: For the reason in 1.c.i.2, fewer reads devoted to the biological sample we want to be observing

 Fourth, why might rare clonotypes be eliminated as suggested in 1.c.i.2? Surely  having "too much spike" won't be the cause of rare clonotypes being missed, unless the percent spikes gets very high. If it's just a few percent, it can hardly be a problem can it?  Also, why should one sample with twice as many T-cells as another lead to spike counts half the number? 

 WH: I guess it depends on the percentage - as I understand it, if we have a tumor sample with only 1-3% of the cells comprised of T-cells, the final clonotype read count will be significantly lower than one with 12-15% T-cells. I’m not sure on what these actual numbers would be, and it may not be a problem at all (Dhaarini may have more insight). As far as twice as many T-cells causing half as many spike reads, I believe that is mistaken on my part. I was trying to grasp how gi may play a part in final spike counts, but it looks like that may not be an issue. 

 Fifth, in 1.c.ii is seems a lot of work. I'd want clear evidence of the value before trying it. 

 WH: I agree, and I think focusing on other aspects of the process will cover a lot of the benefit this may have provided anyway. I believe (Dhaarini can correct me) that we do have flow data for most of the samples that have already been processed - maybe we can leverage that in our current analysis of these samples.

 Sixth, in 1.d there is mention of "appropriate", "optimal" and "varying" spike concentrations. Are you totally convinced this is needed? It seems to me premature to speak like this unless you can offer data or arguments to justify it. My feeling is that we don't yet know how well we can do with whatever concentration we're achieving now, indeed I (and maybe others, e.g. Ping) don't know what percents we're getting now. 

 WH: I think this was more dependent on if we were interested in 1.c.ii, which I don’t think we are. The main focus would be to achieve an amount of spikes that we are confident are showing real variation based on amplification bias, whether that is actually 1% of total reads, or if fewer is adequate.

 I know I'm sounding negative, but I'm just questioning our assumptions/knowledge base. Clearly having some data where some samples have been run with spike concentration C, 2C, 4C etc will be illuminating, but what do we know about this issue right now? 

2. Characterize multiplex amplification bias.

 This is clear to me, as it raises the exciting possibility that we don't have 260 unknown biases, but 20+13. I need to produce some more algebra to estimate forward and reverse primer efficiencies, and a way of testing whether these explain the observed (composite) efficiencies. Was there mention of a UW group who have examined this issue? If so, anything published? 
 I think an experiment as in 2.b.i should do the trick. Would you repeat it with a different constant
concentration? 

 WH: I don’t think we had thought of that. We’ll follow up with a rough estimate of the samples we expect to devote to each of these experiments, and perhaps we can add this.

3. Determine influence of T-cell concentration on spike amplification - gi. 

 First, do you sometimes run out of primers, or are they always in excess? I would have thought the competition is for reads not for primers. Am I missing the point here? If some T-cell clonotype is unusually abundant, it might soak up lots of reads, and leave fewer for the spikes...is that the issue, or something different?

 WH: More of a question for Dhaarini I think. If there is a problem with primer amounts, we can always increase them. I think the read competition is an issue as well, although I’m not entirely sure on how to describe it.

 Second, an experiment like 3.b.1 sounds good. As for 3.c, let's wait and see the data. We'll figure 
out something! Do you have a clear sense of what gi should be, or is it just some as yet unspecified adjustment to the analysis which ignores competition?

 WH: No clear sense, just an inkling that higher clonotype concentration could depress reads for spikes. We pool all of the samples together in a single sequencing lane, and I’m still figuring out exactly how that will influence read counts for both spikes and clonotypes between different samples. Dhaarini may have more insight into this. (Right now the final library is an equimolar mixture of all the samples, but we are re-running the samples using an equivolume mixture to preserve the different concentrations of T-cells within samples)

 That's it from me on the planned experiment. I'll be happy to see replies to my comments some time (no great hurry) and to see the more detailed plans as they develop. I'm taking it that someone  there - my guess is Ping, but maybe Wesley - will analyse the blood and the experimental data, and that I'll just add in my 2c worth from the sidelines. Is that other people's understanding?  

 On my part, I will try to deliver a strategy for the blood data, and do some algebra on a multiplicative bias, with a term for the forward and a  term for the reverse primer. If we're very lucky, it might come out exactly, otherwise, it will probably be an MCMC Bayesian analysis. 

WH: From our original document:  

Determine 1% of reads:
Samples will contain 500 ng of gDNA and five different spike concentrations (C1-C5)
25 total samples – 5 replicates for each of the five spike concentrations
What are the actual concentrations of C1-C5?

BG: What was the spike concentration that produced not many "0" spike counts in the previous experiment? I think we can take it a s a reference point. And I was also wondering the gDNA amounts in the current and previous experiments?

I don't know whether increasing concentrations equal amounts (like 100ng - 200ng - 300ng) or by doubling the previous amount (like 100ng - 200ng - 400ng - 800ng) or may be even increasing 10 fold would work better or not? Dhaarini might know better about how concentrations are adjusted in experiments with PCR's and the related constraints and limitations. I was wondering what is the max amount of gDNA one can draw from a mouse and run in the PCR?

I see that in the original document, in experiment 4 (for sorted T-cells), three amounts of T-cells were suggested increasing ten-fold: 100, 1000, 10000. I know that we are not planning to attempt for this experiment for the time being but just comparing it with experiment 3, and seeing that in experiment 3, T-cell concentrations were suggested increasing in equal amounts: 100ng, 200ng, 300ng, 400ng, 500ng. Is there a rationale behind this?

Characterize amplification bias:
Samples will contain spikes (C5) and primers, no gDNA 20 total samples

Determine influence of T-Cell concentration on amplification bias (gi)

Samples will contain 5 different concentrations of gDNA (100ng – 500 ng) and which spike concentration? C5?

BG: I guess C5 or may be C3 or C4, if C5 is a somewhat high concentration but just added to the experiment to see the trend of the counts.

Will use transgenic and wild type mice? 

BG: Yes, will use them to see if there is some gi effect. It might be a good idea to look at transgenic 1, transgenic 2, 50%-50% mixture of transgenic 1&2, WT 

How many samples per?

BG: I guess it makes 100 samples in total (5 replicates for each gDNA concentration (5 different concentrations), 4 different types). 

Burcu, I think you had written some hard numbers for the last one? Also, do we want to increase the number of samples if these are the only experiments we’re running?

BG: I counted 145 samples. I also wonder if these are the only experiments we are running... Dhaarini asked about his suggestions about primer iteration experiment but he said he prefers to think about it first -- but he referred to the algebra part I guess. Whether designing of this experiment pending until further discussion about "primer independence" is an unknown to me. 

BG: We didn't specified hard numbers for the control experiments with Dhaarini. We only thought that three spike concentration levels (C1 - C3) should be fine for the second experiment (where we fix the genomic DNA level). But we thought keeping the five different concentration levels is better for the third experiment (where we use C3 spike concentration and use monoclonotype 1 & 2, %50 mixture of 1&2, and WT mouse), because we are trying to see/catch a pattern in spike counts relative to gDNA counts. Dhaarini said she doesn't have the hard numbers for spike concentration levels, she says she knows exactly how she prepared/adjusted the spike concentrations for the batch that produced "not many 0" spike counts and the one after that, which produced "many 0" spike counts, but she said can measure them if we want. We talked about the primer iteration part and we both thought it would be good to experiment with primer levels and at least have some data to work on if there is some space left in the batch. In the meantime, I was going to think about the ways to analyze whether forward and reverse primers are independent. Then we would have 33 levels to work on. 

TS: (Referring to initial normalization calculations) This once again highlights the importance of replicates and positive controls, for testing the effectiveness of any proposed normalization, even ones which use no spike data for that experiment. 

DM: Based on the rerun-160107 analysis, the equivolume strategy has produced better results that correlates with the biological data. Now Lisa wants to resequence all the previous batches with the equivolume strategy. 

DM: Based on our discussions, we are incorporating several changes to our methodology and workflow which includes:
 
1.       Primer iteration to minimize the amplification bias pre-sequencing.
2.       Increasing spike concentration for non-zero spike counts in the final reads.
3.       Adding PCR batch control to normalize PCR batch differences.
4.       Equivolume mixing of samples for sequencing as opposed to the Equimolal mixing.
5.       Adjust template concentration and number of samples per library to achieve a maximum sequencing coverage (up to 30X).
6.       Incorporate duplicates, more positive and negative controls per sequencing batch.

WH: Do you have the PCR batches as well as the dilution factors for 150826 that you could send me at some point today?

DM: I am waiting for the dilution factors from Bob. PCR batches: For both 151124 and 160107, samples 1 to 96 were run in the first plate and the rest were run in a second plate. For 150826, it was done in several batches – I need a little more time to figure that out.

TS: For the moment, I’d like to assess the quality of the normalisation based in (EB) and (IND).  If you look at the last think I got from Ping, it suggested that the EB method might well work with alpha = 2 and beta = 600. Just how sample type or sample specific the alphas and betas should be, only trying it on a variety of samples and types will tell. Meanwhile, judging from Ping's results, these values should be reasonable for both blood and ffpe. They will get over the problem of zero spike counts, but the real challenge is: how do we tell if it helps? My generic approach would be to see if replicates are brought closer, if replicates exist, and if the signal for known positive controls is strengthened, if they exist. If there are neither replicates or positive controls, then something special might need to be devised, or some follow-up experiments conducted, along the lines of the goals of the study. 

## Method Development:

TS: About zeros, that's an issue easily dealt with (e.g. add 1 to every count), without losing the sample specificity of the normalization. I'm not saying that adding 1 to every count is the best thing to do, but just illustrating that this problem has a simple fix. In general we may well want to shrink the counts towards some shared value, as one does in the empirical Bayes estimation of variances in microarrays (low ones come up a bit, high ones go down a bit), and this should deal with zeros. For example, if we had some idea of the expected values of these spike counts (from the concentrations of the synthetic templates and the expected number of cells), we could think slightly Bayesian, and use these expected values (and some distribution such as the Poisson) as priors, estimate the expected values from all the samples, but still have sample-specific normalization. This would be the classic empirical Bayes or "borrowing strength".
I'm not saying this is what should be done, as I still know nothing about the data, having just read one document, just illustrating a possible way of dealing with zeroes. (BG: I think this makes a lot of sense but I am still worried about most spike values clustering around 0 and experimental noise. Hopefully we can get a much better resolution once we increase the spike concentrations.)

So for me to get what's going on here, I'd welcome reassurance that (zeros aside), the aim here is (to the extent possible) to use a sample's counts for the spikes to normalize that sample's counts for the  clonotypes. If I get reassured on that point, I will (with respect) begin thinking from scratch, and not try to build on the current procedure, which from the illustrative calculation in that document, seems pretty clearly is not sample specific normalization.. On the other hand, if the current procedure has a rationale that I clearly do not get (other than dealing with zeros), I'd welcome an explanation. (BG: My understanding is that yes - we want (and need) to use the sample spike counts for normalizing efficiency. This however is potentially complicated by the fact that spikes were not measured as well for many samples and potentially the aforementioned gi. We are working on solving these problems so that we can apply sample specific normalization as you suggested. Gi, if real,  is however particularly worrisome and we might need to take it into account in our statistical model as well. -- After a quick look at the 15 scatter plots, I saw mainly positive association, as one might expect in the absence of primer competition. I'm not sure how solid this conclusion is, but I don't see the negative association that Burcu's gi theory might predict. Of course I may be wrong here.)

One important thing to mention early on is evaluation of any normalization method. I typically think of normalization as trying to achieve one of two things: reduce bias without adding too greatly to variability, or reduce variability without adding too much bias, either way trying to come out ahead on some measure such as (but not necessarily) mean square error. We can often see that we have reduced variability by making replicates look more similar, but it's usually harder to check that this is not done at the expense of signal. So I'm inquiring whether you have positive controls (such as a dilution series for some known clonotype) or something analogous, that can be used to gauge how well a (sample specific) normalization is doing. Or, if not that, how will you judge how well we're doing? Again, no hurry, just a thought for future discussions. (BG: That's exactly what we decided to do after the preliminary results after a meeting one week ago. As Dhaarini mentioned in her reply to one of your questions, we are working on the experimental details (only spikes and primers, varying concentrations of spikes and constant concentration of clonotoypes, and vice versa...etc. ) We made an outline but haven't 100% determined the specifics yet and we would like to discuss about them with you during our skype meeting.)

One final point before I leave you for this week. Please don't spend a lot of time on the pile of papers about methods we've used with some success in other contexts (unless you are generally curious), until such time as it becomes apparent that those methods (based on factor analysis or generalized least squares) might help in this context. It is not obvious to me so far that this is the case. However, you will see a lot of stuff there about negative controls (which includes your spikes) and positive controls (as in my comment above), which will show how we think about these issues.

TS: I need to gain an understanding of the factors "to adjust for".. (regarding sample type, sample tcrDNA concentration, batch, and # final spiked-in molecules in each sample) Some are presumably measured, but "batch" can cover a multitude of things. (At this point you might well want to look at one of our papers on unwanted variation, in particular, try the Nature Methods one on removing batch effects from RNA-seq data.) Whether all the things you mention should go into one big Poisson regression model, or whether (to name just one possibility) we adjust the clonotype counts using the spikes, and later deal with sample type, batch, etc using adjusted clonotype counts, is something to discuss.

TS: My comment related to item 5 below (Terry is referring to question 5 in the preliminary questions), goals. If one goal is to relate actual clonotype counts to something like treatment, and not summaries of them such as their total number or diversity, then it may be better to build the normalization into this analysis, and not normalize first, and relate later. Our papers try to explain this point, for when we do differential gene expression, we don't normalize, we include terms in the differential analysis which deal with the issues normalization is supposed to deal with.

WH: A few comments from our meeting. Ping is not worried about the zero spike counts because her normalization method won’t include a division by zero step, which is great, but I think one issue that she was not considering is just the overall low spike counts. Bob was mentioning that since the spike counts are so low, they’re within the margin of error of the sequencer, and we might not be able to trust the differences we observe. For example, if V1J1 has 10 counts and V1J2 has 12 counts, that may not be a real difference in amplification bias and could easily just be error. I’m not sure if Ping’s normalization models will/can account for that.

TS: We are clearly interested in the percent reads going to the spikes with different primer pair combinations. To display these, I think boxplots will be very helpful: ones not only with medians and upper and lower quartiles, but with max and min and outliers (usually outside some multiple of the inter-quartile range) displayed.
This could be illuminating, as we work towards the goal of having these percents a) not so small that Poisson variation is too great, and b) as tightly clustered (low inter-quartile range) as we'd like. Outlier primer pairs, or forward primers or reverse primers, and outlier samples are likely to appear and be useful to learn from. Other ideas for displaying these data should be considered.

TS: Regarding your point 3 below (regarding having 20+13 instead of 260 VJ primer combinations), Burcu's point 2 in the experiment description raised the interesting possibility that the bias in a primer-pair could (slightly, largely or entirely) result from the independent contributions of the bias in the forward and that in the reverse primer. If we had a product formula for the bias term, then instead of 260 biases, there would be 20+13 (-1) bias parameters.
Regarding your point 4 (regarding plotting the percent of reads where the denominator is the total number of reads from only the spikes in addition to the plots in which the denominator to calculate percent of reads is the total reads from both clonotypes and spikes for a sample), having total spikes as denominator would make no difference within an experiment, but would cause problems across experiments. Besides, Burcu's point 1 in her experiment description is all about the percent reads (<, = or > 1%) in the library, where I assume the denominator is all reads, not just those mapping to spikes. Finally, re your point 5 (regarding the newly proposed experimental data), the answer is yes, I mean the data to come. But clearly we have a lot of data already, and I'm very much in favor of milking that for all it's worth, beginning with looking at all the proportions in samples, to primer pairs, to fwd and rev primers separately, to samples of different types, etc etc. Lots and lots of boxplots displayed in an easy comparative mode.

TS: I attach some more notes, showing that Burcu's "primer independence" assumption, as interpreted by me as (IND), leads to a neat normalization formula that deals with (most) zero problems. And it's not even Bayesian. With the estimate of the common expected value I suggest, this procedure is ready to go. I hope and expect it will be helpful, if not optimal. But it should not preclude looking at the count percents as I have recommended. 

Last thoughts for the week. We now have two ways of carrying out the normalization for PCR bias: the empirical Bayes method which I previously described,
yc (β+μ)/(α+ys)      	(EB)

which is sample specific (I've dropped the subscript s on the μ) and the latest
yc,fbμys,++ /ys,f+ys,+b         (IND)
sent just now. The first needs values for α>0 and β>0, but these can easily be obtained by matching the empirical distribution of simply estimated adjustments (i.e. ones with no zeros in the spike counts) to a gamma distribution, e.g. calculating the mean and variance (robustly) and solving for α>0 and β>0.
With two separate approaches, we can a) compare them, and be reassured if they give broadly similar answers, and b) combine them, e.g. 0.1 of one and 0.9 of the other, and see if a suitably chosen combination is better than either on its own. We could combine normalized values or estimates of the scaling factor, or something else. For example, (IND) might "smooth" too much, and so we might try adding in a bit of (EB) to increase sample specificity. It looks like it's over to Ping now, and I hope she will feel free to ping me (couldn't resist!) if she needs clarification.

BG: I looked at the algebra. Thank you very much for simplifying this. We really appreciate your help. Before summarizing what I gather (or what I couldn't gather :) ), I just want to clarify that this "primer independence" was not any of ours' idea. It was an idea that we read in a paper (Carlson et al. doi:10.1038/ncomms3680) and we discussed about. Likewise, we are discussing the experiments collectively. Maybe one day I will have my own concept but today is not that day :)

Before moving forward, I want to be sure that I've understood the next steps: With the two methods you defined, the same data (the one with not many 0's) is going to be normalized and the results are going to be compared and adjusted according to the case. The normalization will be sample specific for both methods. For the second method (with the Independence assumption), instead of the observed counts, the expected counts are taken and this will take care of the 0's and smooth the data . For the time being, I guess, we don't check whether this independency assumption holds or not. (Should we do it for the current or future data sometime? If so, are we going to run some independency test by using chi-square for all samples?, or compare the (expected - observed) values across samples?)
We will come together with Wes and Dhaarini to discuss about the specifics of the experiments and will keep you updated before starting the experiments. 

TS: I guess I didn't read Carlson et al closely enough to find the IND idea there. Regarding originality, I know what you mean. I like to say "I had an idea once....".

Both methods should deal with zeros in the spike counts, and I see no reason to restrict to data with "not many 0's" unless that is a sign that the other data are really bad. Ideally, I'd like to see if we can deal with "many 0's". (In case you haven't guessed, I like to see if I can rescue data others have given up on.)

You are right, both are sample-specific. The EB approach smooths by adding alphas and betas (which need to be estimated: equating the observed mean and variance of preliminary estimates some reasonable number of of the 260 bias scaling functions lambda to alpha/beta (the gamma mean) and alpha/beta^2 (the gamma variance). This can initially be a bit rough and ready.  You could even try alpha=beta = 1, though doubtless better values exist. The IND approach smooths using the row and column margins of the 20x13 FxB primer table of spike counts to get expected counts under independence, and then you get primer-pair specific adjustment factors from this table.

As for checking the independence assumption, it's not quite the same as independence in just the FxB table, as it depends on the clonotype counts too, but it's close.

I'd say initially, let's look at (a) how similar the two sets of scale factors are, and (b) how well either or both normalize the clonotype counts, as judged by agreement on replicate samples, and whatever else you can dream up that assesses a normalization (absent positive controls). Any check of IND should be based on final performance, not (just) on things like chi-squared in the table of counts, though this will surely be a guide.  We can have a philosophical chat about models some time, but in general rough (even poorly fitting) models can give useful answers to questions of interest, and here our initial goal is normalizing, not deciding on primer independence.

There's definitely two distinct aspects to all this right now: trying these two methods, and looking at the data. Later, we hope each will inform the other. 

DM: It looks like we have gathered enough ideas from Terry for normalizing amplification bias. We should also get his insights for different-sample and batch-batch normalizations soon and try to implement it on our preliminary data. Wes: when can we implement Terry’s normalization ideas into codes?

DM: Based on our discussions, we are incorporating several changes to our methodology and workflow which includes:
 
1.       Primer iteration to minimize the amplification bias pre-sequencing.
2.       Increasing spike concentration for non-zero spike counts in the final reads.
3.       Adding PCR batch control to normalize PCR batch differences.
4.       Equivolume mixing of samples for sequencing as opposed to the Equimolal mixing.
5.       Adjust template concentration and number of samples per library to achieve a maximum sequencing coverage (up to 30X).
6.       Incorporate duplicates, more positive and negative controls per sequencing batch.

TS: (After going through the analysis on primer independence) Another quick comment. The initial two normalization ideas I proposed, namely the EB one, which made no independence assumptions, and the IND one, which did, could still be tried, regardless of the outcome of your exploratory analyses. (TS referring to primer independence analysis results) The real issue is  (assuming they can be implemented, and Ping made a great start on the EB approach) whether you can tell if the normalized data is useful, and better in some meaningful way from the un-normalized data.

So we can take it that the independence model (IND) is not a highly defensible one on which to base normalisation. (TS referring to primer independence analysis results) Perhaps it might surprise you to see me say that this doesn’t necessarily imply that (IND) is  totally useless for normalization, more that we can probably do better. As I said in my previous email,  we might want to consider a model intermediate between the full EB for 260 cells, and the one based on (IND) which uses 33 totals. If the block structure visible in the single sample you clustered holds up for all the other samples, I could probably devise a block independence model, say (BIND), which uses  more than 33 count totals, and less than 250. To be honest, I am not sure how that would go yet, but basically the idea would be to suppose independence within V-J block pairs, but make no such assumptions across such pairs. I haven’t seen this kind of dependence model used, but it is so natural someone is bound to have used it before. 

For the moment, I’d like to assess the quality of the normalisation based in (EB) and (IND).  If you look at the last think I got from Ping, it suggested that the EB method might well work with alpha = 2 and beta = 600. Just how sample type or sample specific the alphas and betas should be, only trying it on a variety of samples and types will tell. Meanwhile, judging from Ping's results, these values should be reasonable for both blood and ffpe. They will get over the problem of zero spike counts, but the real challenge is: how do we tell if it helps? My generic approach would be to see if replicates are brought closer, if replicates exist, and if the signal for known positive controls is strengthened, if they exist. If there are neither replicates or positive controls, then something special might need to be devised, or some follow-up experiments conducted, along the lines of the goals of the study. 

Your explorations (TS referring to Primer independence) have definitely been valuable for the step after trying EB and IND, and we'll surely get there some time. 

### Box-Plot Analysis:

TS: We are clearly interested in the percent reads going to the spikes with different primer pair combinations. To display these, I think boxplots will be very helpful: ones not only with medians and upper and lower quartiles, but with max and min and outliers (usually outside some multiple of the inter-quartile range) displayed. Check R for options and perhaps experiment a bit. Also, having pages with rows and columns of box plots can be helpful. It might but possible to print 260 box plots in 20 rows by 13 columns. 

Then we could do the following. Have one boxplot for total spikes across a lot of samples, to see that variation. Perhaps have them grouped by sample type. Interesting also would be to have
such plots across samples where we take the total spikes with a given forward primer (20 sets), and with a given reverse primer (13 sets) displayed in such a way that we can compare.
On the other hand, we could take single samples and make a boxplot of the 260 percent spike reads assigned to each primer pair in that sample, ...later perhaps grouping by sample type.

Summarizing,  we have a 260 x #samples set of read percents. Rows have forward and backward primer labels, columns have sample type labels. So we can boxplot the row entries for each column or set of columns, and the column entries for each row or set of rows.

This could be illuminating, as we work towards the goal of having these percents a) not so small that Poisson variation is too great, and b) as tightly clustered (low inter-quartile range) as we'd like. Outlier primer pairs, or forward primers or reverse primers, and outlier samples are likely to appear and be useful to learn from.

Other ideas for displaying these data should be considered. E.g. PCA/SVD/MDA plots of the percents, by row or by columns, to see primer pair behavior (e.g. points colored by 13 colors, using 20 letters), and the other way around, with samples colored by sample type.

(Question and Answers for elaborating what Terry wanted): We are clearly interested in the percent reads going to the spikes with different primer pair combinations. To display these, I think boxplots will be very helpful: ones not only with medians and upper and lower quartiles, but with max and min and outliers (usually outside some multiple of the inter-quartile range) displayed. Check R for options and perhaps experiment a bit. Also, having pages with rows and columns of box plots can be helpful. It might but possible to print 260 box plots in 20 rows by 13 columns. (This part is clear)

Then we could do the following. Have one boxplot for total spikes across a lot of samples, to see that variation. Perhaps have them grouped by sample type.
(So, are we going to sum the spike counts for a given pair across all samples (170), and have 260 data points in that boxplot? And then do the summation for three sample types separately?)  

There are several variants possible. Say we have 170 samples. Each will have a total percent spikes, that quantity that I learned that you hope to be about 1%.
My first suggestion was just one boxplot which summarizes the mean, upper and lower quartiles and displays the extremes of the 170 percents of total spikes. That's what I 
wanted to begin with, to see how far these numbers are from 1% and how much variation. If there are different sample types (let's say 4: FFPE, FF, CD8, Blood), then this aggregate
boxplot could be split by sample type, and we'd have 4 boxplots, though the percent for each sample is summed over the 260 primer-pairs corresponding to different spikes. As I say, that's
where I wanted to begin.

Interesting also would be to have such plots across samples where we take the total spikes with a given forward primer (20 sets), and with a given reverse primer (13 sets) displayed in such a way that we can compare. ( Just to make sure that we get this right- for a given Forward primer( say V1) we are calculating total spikes across all samples that has V1 as a forward primer, independent of the reverse. Do we want to compare F primers to R primers? I guess in that case we will need to take an "average" since F primers will be summed over 13 R pairs, and R primers will be summed over 20 F pairs - am I getting this right?)   

After making one boxplot (or 4) for percent total spikes (corresponding to one each for each sample type), I wanted to dig down. Rather than jump to 260 percents in one step, I thought 
first break up the percent total spikes into one box plot (or 4) for each of the 20 F primers, we see the variation across Fs, and one boxplot (or 4) for each of the 13 B primers. As with
the boxplot for total % spikes, each of the 20 or 13 would summarize percents for 170 samples (or these broken down by sample type).  

So we are going from 1 (or 4) boxplot for total percent, to 20+13 (or x4) percents broken down by F and B primer separately. I didn't go on to say before, but will now, that we could form 
260 boxplots, one for each FB pair, of the percents going to that primer-pair in each sample, again collecting up 170 such percents. It's possible that careful attention to the R options
for laying out sets of boxplots would permit these to be put on one page of 20 row x 13 columns, each cell having a boxplot such as is possible in gg-plot.
 http://www.sthda.com/english/wiki/ggplot2-facet-split-a-plot-into-a-matrix-of-panels 

All of this is aggregating across samples, so shows us nothing about what goes on within samples. That was the goal of my next set of boxplots. Of course we hope that the aggregate
picture is largely repeated in single samples, but there might be sample-specific issues over and above the lower count values.

On the other hand, we could take single samples and make a boxplot of the 260 percent spike reads assigned to each primer pair in that sample, ...later perhaps grouping by sample type.  (For grouping do you mean dividing 170 plots into three sample type categories for presentation purposes?)    Here I meant take one sample initially, and summarize the 260 percent spike reads in a boxplot. This would be a more concise variant on those plots Dhaarini gave in her slide 15: the top panel of that slide showed every one of 260 counts for one sample, while the lower left panel gave histograms for samples 4 and 27. Instead of either of these two representations, I'm asking for a simple boxplot, one for the 260 counts (converted to percents relative to the total number of reads). If you did all, there would be 170 boxplots, each of 260 primer-pair percents. I'm not suggesting you necessarily do all of these, though it would be interesting to be able to scan through them, stratified by sample type. As we did with aggregating across samples, we could consider doing 20 and 13 boxplots too, with single samples. 

Something I didn't mention earlier, but should have is this. It might be desirable to have the vertical axis not percent, but  log(percent*), where percent* = 100(count+1)/total, so that zeros 
don't cause problems. Taking logs allows us to see across the full range, and not lose the tiny ones to accommodate the large ones. 

Summarizing,  we have a 260 x #samples set of read percents. Rows have forward and backward primer labels, columns have sample type labels. So we can boxplot the row entries for each column or set of columns, and the column entries for each row or set of rows.

Let me summarize again. We have 260 x 170 sets of read counts: rows labelled by primer-pairs, columns by samples. Add two more rows: one the total number of spike reads for that sample, i.e the column total, and the second the total number of reads for that sample.  First, create the boxplot of log(percent*) values from the two new rows. Next, sum across B primers for each of the 20 F primers, to give 20 boxplots of log(percent*) (same denominator) the 20 F primers, and the reverse for the 13 B primers. Finally, start boxplotting the entries in each column (sample), one for each sample. There's 170 of these, so care will need to be taken to be able to visualize them all.  We can also do this for each primer pair, summing across columns. 

This could be illuminating, as we work towards the goal of having these percents a) not so small that Poisson variation is too great, and b) as tightly clustered (low inter-quartile range) as we'd like. Outlier primer pairs, or forward primers or reverse primers, and outlier samples are likely to appear and be useful to learn from.

These suggestions are not intended to be either exhaustive or mandatory. I was just thinking of ways to look at the data you already have, before or as you embark on collecting more. Plots 
make it easier for me to have ideas that might work, and to see the value of the data you already have. In our discussions, I have got the impression - perhaps mistakenly - that you are not
very happy with the data you currently have, and tend to dismiss it. All data has variation, and yours surely has plenty, but it's a big jump from that to conclude that it is not fit for the purpose
you originally intended.  I want to look at it (as above) and try things (as in the exchange with Ping) before we declare defeat with the current data. 

Other ideas for displaying these data should be considered. E.g. PCA/SVD/MDA plots of the percents, by row or by columns, to see primer pair behavior (e.g. points colored by 13 colors, using 20 letters),
and the other way around, with samples colored by sample type.

I like boxplots, but they are not the only game in town. Hence my suggestion of PCA etc above. I like RLE plots even more, and after I see some boxplots, I may well suggest some RLE 
plots if someone is willing to make them. For what they are, see attached paper or ask Mark Dane. 

BG: You are indeed right about being puzzled by the scales. They were inconsistent and some didn't make sense. We have made changes to the VxJ matrice boxplots. I attached the .png picture of it. (The scale is with log base 10, but on the vertical axis "% spike counts" is shown (For example, ^-2 on the vertical axis translates into 0.01% spike counts. - FFPE produces similar box plots to the control but with many outliers around lower values like a tail.) We will send you the full report as soon as we are done with the changes to the second question.  

TS: Is your color code:  Red = blood, blue = FFPE, green = sorted cd8?   

I agree that there is an inordinate number of lowliers in the blue boxplots. Given that formalin fixing interacts with PCR in several ways, see e.g. 
http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0077771 
you might have to treat the ffpe differently. When you have the analogous plots by F and B primer, you will see the extent to which it is primer specific.

BG: Yes, my color code is Red = blood, blue = FFPE, green = control. 

Thank you very much for the link! And yes, indeed the plots by forward and reverse primers showed the extent to which the lowliers of FFPE is primer specific. I am sending the full report as a knitr html file to the other email thread -- this way everyone would see it.

BG: I think we fixed the problems you pointed out. Please find the attached knitr html document. The scale is log base 10 for all plots but the first one. The vertical axis shows the percent spike counts. (For example, ^-1 on the vertical axis maps to 0.1% spike counts.) For seeing the vertical axis of the last plot, you might need to open it in a new tab in browser or save the picture as .png and then view with an external viewer. 

TS: Did you talk to Burcu about what she found with the FFPE samples. There seems a possibility that the PCR conditions might need changing for them. I know I'm a statistician, with no right to tell you these things, but I am sure you will be kind to me as you disregard my input. .

DM: Thanks you for the info. No, I am not aware of what Burcu has found out with the FFPE samples. Why do you think I have to change the PCR conditions. If I change the PCR conditions for just the FFPE samples, I would not be able to compare them with the rest, right?  

### Initial Results:

TS: Your quick look at the data shows how challenging it is going to be. (Referring to initial normalization calculations) Not only do we have large differences between sample types (blood, FFPE, sorted CD8 etc), we have enormous batch differences.The PCA plots show this most strikingly. But I am not (yet) deterred: we may be able to do something visibly good with these data.

I guess initially a useful number for each sample would be "total number of spike reads", because we may end up having very few for any particular primer pair, but enough for that pp's F-primer and B-primer to be able to use the independence approach.   More generally, we are going to have to wait till Burcu and Wes get their plots right to see how things look at the F and B primer level. So it's still early days as far as looking at these data is concerned.

Also, I don't think we need to estimate alpha and beta on a sample by sample basis. How about initially just using one sensible pair for all samples of one type or one batch or for all.
After all, we're just crudely trying to deal with low numbers or zeros, with a distribution on the factors lambda, and whether that distribution is new for each sample, or sample type or batch, or
is one for everything,  is purely hypothetical at this point. If using alpha and beta is seen to help, we might be able to try a few plausible combinations, and see if the results are discernibly better or worse. If they are, some crude optimization might be in order, but initially, I'd say just plausible values for all. Similarly we might want to see how varying the mu changes things. I think that ultimately, all this will be much more driven by the variability in the data than the values of alpha, beta or mu.

TS: I just wanted to elaborate a little on my remark below about the alphas and betas. It seems to me that we might well entertain the idea of using lambdas estimated in one context, e.g. FFPE, in another, e.g. blood, when we have little or no usable spike data in that other context. It all needs to be tested, of course, but if these factors lambda really do represent the amplification biases of primer pairs, then we might even get good enough estimates of them from some samples of some sample types to be able to take them as "known", and use them with other samples of the same type or even with samples of a different type, without their own set of spike counts. Some spikes will probably still be necessary to provide common standards for comparing different batches, etc, estimating the mu. 

This once again highlights the importance of replicates and positive controls, for testing the effectiveness of any proposed normalization, even ones which use no spike data for that experiment. 
 
As usual, this is just a thought, but perhaps one worth keeping in mind. Indeed I'd be surprised if no-one else on the team has had a similar thought.

## Coverage: 

WH: As far as 30 reads per CDR3 sequence:
If we have 170 samples, each with 150,000 T-cells in them, that will be 765 million reads required to achieve a depth of coverage of 30 reads/sequence. I know there will be some variation in there, because not all samples will have 150,000 T-cells, but something to consider.

In addition, we may want to re-evaluate Proposed Experiment 2 from the control run (500ng DNA with C1-C5 spikes). As Julja mentioned, there is no way to put in a single spike concentration and achieve spikes as 1% of reads in all samples, due to the variability in T-cell content. I still feel that we need to find some way to a priori determine approximate T-cell concentration in each sample and then adjust our spike concentration accordingly.

And finally, the different sequencing depth that we’ll get depending on T-cell concentration is important as well. I’m not entirely sure how to implement the relative scoring that Julja was talking about, but if we have two samples, and Sample A has half as many T-cells as sample B, the clonotypes identified in Sample A will, on average, have twice as many counts. We’ll have to take that into consideration.

DM: There is no way to have 150,000 T cells in one sample. The maximum number of T cells that can be present in mouse blood is 1.79 million in 1 ml.
We use only 100 ul of blood – so 179,000 T cells. From this we elute DNA in 100 ul, from which only 10ul is used for PCR. So 17900 cells maximum in one PCR reaction for BLOOD.
So BLOOD is where T cells are in high numbers, may be next to thymus or lymph nodes. In other tissues only a fraction of these T cells from blood infiltrates and proliferates if necessary. 0 to 15% of T cells is the infiltration percentage in the entire tumor observed in human ovarian cancer. We use only 400 ng of DNA from tumor tissue – not the entire tumor. Anyway, my point is, in tumors the T cells should be definitely lower than the blood number (17900).
 
Also, I think this way we can approximate the number of T cells in blood and tumor – but knowing the exact number of T cells before we start is not possible for our assays. This is why I think estimating the number of T cells post sequencing may be important.

WH: Adequate Coverage Depth

Problem: Variable sample concentration combined with equivolume pipetting into our sequencing mixture means that certain samples will have more unique VDJ sequences (higher diversity) on the Illumina flow cell than others. This higher diversity means that each VDJ sequence from that sample will be sequenced fewer times than the VDJ’s of a less diverse sample. We need to determine if this is true or not.

Approach: We have flow data for the equivolume batch (equivol_DNA160107). This will tell us the approximate concentration of T-Cells within each of our samples. We have clonotype count data for each sample within this batch as well. Assuming our MiXCR parameters are appropriate, we can use clonotype counts as a proxy for depth of coverage. We want to see if there is a correlation between T-Cell concentration of our sample and average depth of coverage. We expect there to be a negative relationship.

Correlate to Adequate Coverage Depth – MiXCR Parameters

Problem: Ensure that it’s appropriate to use clonotype counts as proxy for depth of coverage. Is there over clustering?

Approach: Review MiXCR docs and our submit scripts for read clustering parameters, mismatch tolerance, etc. Determine clustering frequency and compare to standard sequencing error rate.

JB: If Dhaarini's goal is detection of distinct D-regions, post hoc adjustment of read counts based on VJ amplification efficiency wouldn't help.  D-regions whose VJs amplified poorly and thus gave lower coverage by unique reads would continue to suffer detection bias.

At the moment, we could ask for help with power analysis for D-region detection in terms of depth of coverage.  

## Independence Analysis:

WH: I attached the Adaptive paper and highlighted where they mention their primer iteration on page 4. They increase each primer two-fold and four-fold individually. If we wanted to do replicates of that, that’s four samples per primer and 33 primers, so 132 total samples. Page 8 has a slightly more detailed description.

Also on page 4, they run an ANOVA on their baseline amplification bias test to confirm primer independence. I think this is something we can do with our current data and then again with the control run experiment data.

On page 3, I highlighted where they discuss identifying off-target amplification. Is this something we need to be concerned about?

WH: I’m going to be trying to make sense of Terry’s algebra a little bit, and also was hoping we could run that ANOVA for primer independence. 
 
BG: Terry thinks we are not concerned about testing independency assumption at this point. But it definitely doesn't hurt to look at. We might think about running a chi-square test instead of ANOVA...

WH: Primer Independence – Primer Identity

Problem: Regression model using primer interactions describes more variation in spike counts than additive model. Which primer pairs contribute the most to this increase in variance explanation? Is this trend consistent across batches?

Approach: Run multiplicative linear regression model 260 times, each time, removing an individual V/J primer combination from the model. Record R^2 for each run of model and place in a table with the V/J combination identity. Determine any combos that reduce R^2 significantly higher than the average. Repeat for all batches and see if the same V/J combos are the biggest contributors to R^2 deprecation. 

Primer Independence – Other Factors

Problem: Samples had varying concentrations of T-Cells, but equal amounts of spikes (which is what we’re using for this analysis). Do the different concentrations of T-Cells have any influence on the spike counts? The samples in this sequencing batch come from two different PCR batches. Will PCR batch-effect influence the spike counts?

Approach: Use dilution factor and batch ID as two more explanatory variables within our model. Add them to both additive and full multiplicative models and see if R^2 increases.

JB: One adjustment on the regression: luckily it's not necessary to > Run multiplicative linear regression model 260 times R has a function step() to run forward and backward stepwise addition of terms with parameters to set criteria for parameters coming in and out of the model.  I recommend running in both directions (forward == adding and backward == dropping parameters) — both are informative.

When we are down to a couple of models, R's anova() function is set up for comparison of variability explained.

Chi squared independence test (From Burcu's and Terry's interchange)

Chi square independence test on a VxJ matrice (13X20) There will be 260 cells in the matrice.
Test the contribution of each cell by looking at the Pearson Residuals as well. Start with a few samples for which the counts are reasonably large (relative to the whole data set), and then form the 13x20 array of counts for each separately. For each of these, calculate expected E under the null hypothesis of independence

Additional details on the chi-squared approach:

E for a cell = row total x column total / grand total.

Letting O be the observed count in a cell, the 12x19 df. chi-squared statistic is sum over the 260 cells [(O-E)^2/E]. We are less interested in this and more in looking at the tables of Pearson residuals (O-E)/sqrt(E). Check whether there are patterns which suggest important deviations from independence. We don't really want to test the formal independence hypothesis, we want to know whether the deviations from independence are a) sufficiently large as to require paying attention, and b) interpretable, e.g. restricted to one or a few Fs or Rs.

We are hoping to see the pattern of residuals in one sample at a time, maybe even just the signs. Filling in the 260 boxes (for one sample) with colours as in a heat diagram would be useful too. Definite clear patterns could emerge from looking at the residuals of several individual samples.

Some boxplots are attempted. (attached). I thought seeing boxplots of (O-E)^2/E as well as Pearson Residuals ((O-E)/sqrt(E)) for every sample in the V*J matrix would be helpful. (170 data points in each boxplot) From the boxplots of the "squared pearson residuals "[(O-E)^2/E] ", we could see whether a particular V or J is producing higher values in general. From the boxplot of "pearson residuals "((O-E)/sqrt(E))", we could see the direction (negative or positive). Patterns could be evaluated by looking at a big printout. (At a first glance, tissue type affects the independence heavily. When looking at controls, especially J2-7 seems problematic (corresponding row shows more deviation from 0 than other rows)). 

If there is primer dimerization, independence would be greatly affected! Dhaarini is repeating the experiment with lower primer concentration and with some additional precautions. This upcoming data would be much more reliable to work on.

TS: I couldn't resist having a quick look at your animation. Very cool! Thanks. May I come back with a request? That when you get time, you repeat it with the ordering as in the bi-clustering later in your report? There I see the first 6 J primers, then the next 4, then the last 3, each behaving a bit like a block, and similarly the the first 6 V primers, then the next 7, then the last 7, also each being a bit like a block. It would be good to see if this is the case across all samples. Then we might be able to devise something intermediate between full independence and total generality. 

Another quick comment. The initial two normalization ideas I proposed, namely the EB one, which made no independence assumptions, and the IND one, which did, could still be tried,
regardless of the outcome of your exploratory analyses. The real issue is  (assuming they can be implemented, and Ping made a great start on the EB approach) whether you can tell if
the normalized data is useful, and better in some meaningful way from the un-normalized data.

TS: I have now had a chance to go over what you sent me. You have nailed the main points, so I don’t have much to add. There is indeed a ton of V-J association between the counts cross-classified by V and by J.  The example you gave {V15, V16} by {J1-4, J2-2} picks out 4 cells with (highly) positive residuals on the diagonal and highly negative residuals in the anti-diagonal of the 2x2 table they form. I simply observe what you will have observed, that they are in different blocks in the lower part of the table in your clustered version for one sample. 

So we can take it that the independence model (IND) is not a highly defensible one on which to base normalisation. Perhaps it might surprise you to see me say that this doesn’t necessarily imply that (IND) is  totally useless for normalization, more that we can probably do better. As I said in my previous email,  we might want to consider a model intermediate between the full EB for 260 cells, and the one based on (IND) which uses 33 totals. If the block structure visible in the single sample you clustered holds up for all the other samples, I could probably devise a block independence model, say (BIND), which uses  more than 33 count totals, and less than 250. To be honest, I am not sure how that would go yet, but basically the idea would be to suppose independence within V-J block pairs, but make no such assumptions across such pairs. I haven’t seen this kind of dependence model used, but it is so natural someone is bound to have used it before. 

For the moment, I’d like to assess the quality of the normalisation based in (EB) and (IND).  If you look at the last think I got from Ping, it suggested that the EB method might well work with alpha = 2 and beta = 600. Just how sample type or sample specific the alphas and betas should be, only trying it on a variety of samples and types will tell. Meanwhile, judging from Ping's results, these values should be reasonable for both blood and ffpe. They will get over the problem of zero spike counts, but the real challenge is: how do we tell if it helps? My generic approach would be to see if replicates are brought closer, if replicates exist, and if the signal for known positive controls is strengthened, if they exist. If there are neither replicates or positive controls, then something special might need to be devised, or some follow-up experiments conducted, along the lines of the goals of the study. 

These issues are something that you may know about, or perhaps can discuss with Dhaarini or even Lisa. Your explorations have definitely been valuable for the step after trying EB and IND, and we'll surely get there some time. 

BG: Thank you for going over the report. I've attached the animation with clusters. They show V-J block patterns across samples like the previous sole clustered heatmap. Animation is attainable by ggplot, but ggplot doesn't do the clustering by default. So, I figured that "heatmap2" command (which I used for clustering the one sample in the previous report) uses euclidean distance and h clustering. I configured ggplot doing the same. The blocks' order changed (in the previous one the order of blocks was 6, 4, 3 for J primers, and then 6, 7, 7 for V primers. Now, the order of blocks is 3, 6, 4 for J primers, and 6, 7, 7 for the V primers.) but the primer identity in the blocks as well as the blocked pattern are preserved. I guess it wouldn't change anything mathematically.

BG: I wondered something about interactions: Could they be spike oligo interactions rather than primer interactions? Interactions don't seem to be associated with a certain primer..

TS: You are wondering what is causing these associations, and speculate "spike oligo interactions" rather than "primer interactions".

I have to confess that I'm not confident I understand the origin of the counts you analyzed. My understanding is that you have only 260 spikes and 33 primers, and that you start with
equal amounts of each of all 260 spike-ins = synthetic templates. Presumably the primers are in great excess. And then you do a fixed number of PCR cycles before sequencing the result.
Then you count the number of copies of each of the 260 spikes that are sequenced, and put the counts into the 13x20 table, and away we go. Is this right? 

Possible explanations for different counts of spikes:

The spiked oligos should not interact with the primers until the denaturing step of the PCR, agree? And then how that goes depends on the hybridization kinetics of the primers and the spikes. 

I guess the Tm varies for the different primers, due to different GC and other dimer composition, tendency to secondary structure, etc. and it takes 2 to amplify a spike.
Do you have the Tm's for all 33 primers? Is it possible that you might have pair categories such as both high, both low, one high, the other low? Could that explain the results?

http://openwetware.org/wiki/Primer_Tm_estimation_methods

You say that the interactions aren't associated with particular primers, but how could they be? One primer might have a very low Tm, but it's never working alone, always with another
primer. Is it possible to interpret the blocks in terms of some biophysical quantity such as #GC or #AT (cf Marmur formula)? Dhaarini may guess if you show her the blocks pairs. 

Perhaps I am misunderstanding things here. Just thinking aloud. 

BG: I think it would be really good if we can check whether the interactions are due to Tm values. If Dhaarini could provide the Tm's for primers, we can check the corresponding deviations from independence by looking at the residuals and heatmap. If they agree (for low Tm, there should be positive deviation and for high Tm there should be negative deviation.) these blocked interactions could be explained and we could get some relief.

If it seems to be the reason, then we could discuss the further steps accordingly (we could redesign the primers or find a way to take this finding into consideration and incorporate it in the mathematical equation in a meaningful way. (Instead of multiplying the corresponding row sum and column sum for a cell, I initially thought about taking the minimum of row total or column total into consideration somehow but it seems like it is not reasonable because forward and reverse primers don't wait for each other to operate... Need to think and discuss more on that)). 
