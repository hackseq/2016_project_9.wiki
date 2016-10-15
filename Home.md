Welcome to the 2016_project_9 wiki!

# Original project description
The genetic diversity in Africa is immense. The diversity across the entire continent has not previously been captured on any commercial SNP array to date. Developing a cost-efficient and representative genotype array with SNPs that provide good coverage across the African continent is key to conducting large-scale medical genetic studies in Africa I propose a project in which we write a SNP selection algorithm applicable to whole genome sequence (WGS) data. This will involve writing an algorithm that chooses SNPs that tag other SNPs most efficiently across individuals from several African populations. This will be applied in conjunction with a commercial lists of pre-approved SNPs, lists of SNPs of general interest and various lists with ranking of SNPs in order to select a set of tag SNPs that can be put on a commercial SNP array. We intend to write the code in Python. Other tag SNP selection algorithms exist, but none of these are geared towards handling WGS data efficiently. By making use of random access to block gzipped files we intend to write a memory efficient algorithm applicable to WGS data. We envision this algorithm being used in combination with existing imputation methods to make use of haplotype (multi-marker) tagging in addition to simple pairwise LD. We aim to provide a fully functional piece of software and a list of tag SNPs at the end of hackseq. 

# Team
* https://github.com/tommycarstensen - Tommy
* https://github.com/awreynolds - Austin
* https://github.com/dfornika - Dan
* https://github.com/ameintjes - Ayton
* https://github.com/shaze - Scott
* https://github.com/marciam - Marcia
* https://github.com/jocelynjyl - Jocelyn
* https://github.com/alyeffy - Alyssa - not present Oct.15
* https://github.com/vmon588 - Vince
* https://github.com/brianlee99 - Brian

# Group Communication
https://hackseq.slack.com/messages/project9/

# General Help
* https://hackseq.slack.com/messages/tech_support/
* https://hackseq.slack.com/messages/git/

# Tomm's proposed tasks in advance of Hackseq
1. Calculation of LD values with existing code (e.g. PLINK) or new Python code (medium task).
2. Selection of tag SNPs from phased (and unphased) data with new code (big task).
3. Automated calling of the LD based method and IMPUTE2 in each cycle of a hybrid algorithm, if we choose to go down this path. Making all elements of the code play well together. (big task)
4. Evaluation of the hybrid and strictly LD based algorithm (big task).
5. Evaluation of our algorithm (speed and accuracy) against existing algorithms; e.g. TAGster (big task).
6. Write a paper (medium task).

# Saturday Morning action items
- Ayton - to get 5 different references panels, each with 1 population left out, in IMPUTE format (excluding ref populations) (?)
- Scott, Vince, Marcia - calculate LD on 1000G data using PLINK
- Austin, Jocelyn, Dan, Brian - to write outline about how to process chromosomes separately
- Dan, Tomm - tag SNP selection
- Marcia - document on Github

# misc notes from first planning discussion
-PLINK to calculate LD
-push every
-- someone gets 1000G haplotype panel and get PLINK, start calculating LD values
- capture common variation,
- emphasis on writing algorithm, not producing SNPs, data is limiting
- select tag SNPs from each of 5 populations, impute with whole panel, exclude population we're going with...
- Ayton to get 5 different references panels, each with 1 population left out, in IMPUTE format (excluding ref populations
- calculate LD panels - Scott, helped by Vince, Marcia
- TAGster won't work on

- VCF files - can come 1000G, FTP site,
- - will be computationally heavy in the end when we run the algorithm, can be run on a laptop
main problem with Tagster is it takes too long and uses too much memroy
- SNP lists - ?
- when 2 tag SNPs, choose the 1 with higher score (Affymetrix?) - white list
- white list and black list
- pre-selected SNPs
- ignore indels
- input: a vcf for multiple chromosomes
- output: ~1M tag SNPs - then extract population...impute missing SNPs, see how well it compares
- don't use rs IDs
- build 37
- Illumina has uploaded probe design scores (may be proprietary data). This data summarizes how well SNP chip probes can be designed based on Tm, sequence complexity, etc.
- Dan and tomm - tag SNP selection
- Jocelyn - asynchronous processing?
- VCF files will be split by chromosome -
- Austin - could we have algorithm run separately on each chromosome?
- Austin and Jocelyn - to write outline about how to process chromosome separtely
- parallelization wouldn't work since won't know budget for each chromosome
- Vince - option on command line to choose 

# Calculation of LD panels
PLINK 1.9
chromosome 20 to start



