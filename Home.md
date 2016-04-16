# What does Mango do?

Mango processes ChIA-PET sequencing data (in fastq format) and determines statistically significant DNA-DNA interactions (loops) between pairs of genomic loci bound by the target protein. Mango performs the following five steps which can run all at once or one at a time:

* Linker parsing: finds and removes linker sequences.
* Read alignment: aligns reads to the genome using bowtie.
* PET filtering: removes reads potential due to PCR duplication and organizes reads into bedpe format.
* Peak calling: calls DNA binding peaks using MACS2.
* Interaction calling: expceted interaction frequecnies are modeled based-on both peak depths and distances between peaks and statistically significant deviations are reported as interactions.

# Linker parsing

During ChIA-PET library preparation DNA linker sequences are ligated to the ends of genomic DNA fragments.  These are then ligated together under dilute conditions to give rise to DNA fragments that contain genomic DNA followed by two linker sequences and another region of genomic DNA.  These fragments are sequenced via paired end tag sequencing.  The first step in the Mango pipeline involve finding the location of linker sequences.  Using default settings (keepempty = FALSE) PETs are only retained if a linker sequence can be found in both reads.  The user can specify two linker sequences to look for.  Only PETs that contain the same linker sequence at both ends are retained.  If only one linker sequence was used during library construction, enter the same sequence into linkerA and linkerB.  After identifying the location of linker sequences Mango trims the reads to remove the linker sequence (and any sequence after it).  PETs are further filtered to retain only PETs whose linkers were found within a certain range (by default 15-25 bp into the read).  These limits can be adjusted using 'minlength' and 'maxlength'.  All retained PETs are printed out into files named ..._1.same.fastq and ..._2.same.fastq.

Some ChIA-PET protocols now use a transposase-based method to generate sequencing libraries ('tagmentation').  Libraries prepared in this fashion require several important changes to the Mango default parameters.

* --keepempty TRUE. Because many of the resulting reads are now quite long, it is common for the linker sequence not to be present in the read.  Therefore 'keepempty' should be set to TRUE.
* --maxlength 1000. tagmentation-generated libraries have variable length stretches of genomic DNA (as opposed to the ~20bp stretches generated using the original MmeI-based protocol).  Therefore 'maxlength' should be set to a value longer than the readlength sequenced.
*  --shortreads FALSE. The longer reads resulting from the tagmentation-generated libraries require different alignment parameters.  Mango determines which parameters to use based on the 'shortreads' parameter.  Therefore 'shortreads' should be set to FALSE.

# Read alignment

In the second step reads are aligned to the genome (separately for each end of the PET) using [bowtie](http://bowtie-bio.sourceforge.net/index.shtml). If 'shortreads' is TRUE the following bowtie settings are used:

    -S -v 0 -k 1 --chunkmbs 500 --sam-nohead --mapq 40 -m 1

If 'shortreads' is FALSE the following bowtie settings are used:

    -S -n 2 -l 50 -k 1 --chunkmbs 500 --sam-nohead --mapq 40 -m 1 --best

The value of the 'shortreads' parameter should be TRUE if the original ChIA-PET protocol was used and FALSE if tagmentation was used to generate the libraries.

# PET filtering

The SAM files generated in step 2 are organized into BEDPE format and filtered to remove reads that could be due to PCR duplication.  As of version 1.1.6, this step also generates a plot of the distribution of PET distances (distance between the reads on either end of a PET).  In our experiences these plots are the single best predictors of ChIA-PET library quality.  PET distances of less than 10Kb are often the result of self-ligation.  PET distances of greater than 1000Kb are often the result of non-specific interactions (either in the nucleus or during the proximity ligation step). PET distances ranging from roughly 10Kb-1000Kb are the useful reads in identifying looping interactions.  An example of a plot generated in step 3 of Mango is shown below.  That library would be considered of average quality.  The 10-100Kb peak is a decent size.  In an exceptionally good quality data set the height of the 10-100Kb peak would exceed that of the >1000Kb peak.

[[images/Mango_Example.png]]

# Peak calling

Peak calling involves three steps.  First, tagAlign files are generated from the .rmdup.bedpe file.  Second peaks are called using MACS2.  Finally, peaks are extended by a user-defined distance (default = 500 bp) in both directions.  Overlapping peaks are merged into one peak.  Alternatively, users can supply their own peak file.

# Interaction calling

Step five, interaction calling, is the most involved step in the Mango pipeline.  The first part of step five is determining the self-ligation cutoff.  In ChIA-PET experiments many of the PETs result from 'self-ligation' of DNA or circularization of DNA fragments rather than ligation of two interacting DNA fragments.  The reads in PETs resulting from self-ligation tend to be very close to each other.  And because these PETs arise from a single piece of DNA they will always align to the same strand (++ or --) and never to opposite stands (+- or -+).  Mango uses this information to estimate the fraction of reads at a given distance that are likely due to self-ligation and sets a PET distance cutoff based on that estimation.  By default Mango sets that cutoff at 5%.  Mango also produces a plot that shows the estimation.  An example plot is shown below.

[[images/DP.var_RAD21_K562_std_2.0.distance.png]]

The next part of step five is to group PETs into putative interaction pairs.  Only PETs that link two peaks are retained.  And the total number of PETs linking any two pairs of peaks is counted.  Next, Mango filters putative interaction pairs based on chromosome.  All chromosomes with a "_" in their name are filtered out.  Filtering according to the setting 'chrominclude' and 'chromexclude' is performed next. Mitochondrial chromosomes (i.e. chrM) should always be excluded.  For female samples 'chrY' should be excluded.  Failure to exclude these chromosomes could lead to errors.

In the third part of step five Mango models the likelihood of observing a PET between any pair of peaks as a function of both the peaks depths (product of the read depths at each end of the peak) and the genomic distance (length (L)) between the two peaks.  To accomplish this Mango build for models: (1) The likelihood of observing a PET linking peaks of a certain distance, (2) the likelihood of observing any pair of peaks of a certain distance, (3) the likelihood of observing a PET linking peaks of a certain peak depth (product of peak depths), (4) the likelihood of observing any pair of peaks with a certain peak depth (product of peak depths).  An example of these models is shown below.

[[images/DP.var_RAD21_K562_std_2.0.models.png]]

Using these individual models, Mango then build the final model of expected PETs based on the product of peak depths and the length between two peaks.  A depiction of the resulting probabilities is shown below.

[[images/Mango_Modeling.png]]

Mango, uses these probabilities to estimate a p-value for each putative interaction.  The p-values are adjusted to account for mulitple hypothesis testing using a user defined method (Benjamini-Hochberg (BH) by default).  Finally, interactions are filtered according to user define FDR and minimum PET settings.

