This article describes the scientific rationale for spiking variants into sequencing data, the selection of BAMSurgeon as the underlying tool, and the syntax for using the basebuddy spike command.
1. The Science: What Are Spike-In Variants?

In genomics, a "spike-in" is the process of computationally introducing known, artificial variants (SNPs and Indels) into an existing sequencing dataset (a BAM file) at a precise variant allele frequency (VAF). This technique creates a dataset with a perfect "ground truth," which is essential for developing, validating, and calibrating bioinformatics pipelines.

The primary applications for spiking in variants include:

    Variant Caller Benchmarking: This is the most common use case. To measure the performance of a variant caller (e.g., Mutect2, VarScan2), you need to know exactly which variants it should detect. By spiking known variants into a real BAM file, you can run your caller and precisely measure its performance:
        Sensitivity (Recall): Of the variants you spiked in, what percentage did the caller correctly identify?
        Precision: Of all the variants the caller reported, what percentage were the true variants you spiked in?
    Limit of Detection (LoD) Analysis: You can spike in variants at progressively lower VAFs—for instance, at 5%, 2%, 1%, and 0.5%—to determine the minimum frequency at which your assay and pipeline can reliably detect a mutation. This is crucial for applications like cancer liquid biopsy, where tumor DNA is often highly diluted.
    Pipeline Validation: Before deploying a bioinformatics pipeline in a clinical or research setting, you can use a spike-in dataset to confirm that all steps (alignment, post-processing, variant calling, and annotation) are functioning as expected.

The process involves selecting and editing the sequencing reads within a BAM file that overlap the locations of the desired variants, thereby creating synthetic mutations while preserving the realistic noise and quality characteristics of the original data.
2. The Tooling Selection: Why BAMSurgeon?

BaseBuddy integrates BAMSurgeon for variant spike-ins. It was chosen for its precision, realism, and widespread acceptance as a gold-standard tool for this specific task.

    Realistic Mutations: Unlike methods that simply alter a reference genome and re-simulate all reads, BAMSurgeon operates on existing alignment data. It intelligently selects reads covering a target site and mutates them while preserving the original read structure, base quality scores, and mapping information. This creates a highly realistic dataset that includes the authentic biases and error profiles of the original sequencing experiment.
    Precise VAF Control: BAMSurgeon allows the user to specify a target VAF and meticulously alters the necessary number of reads to achieve this frequency at the specified location.
    Support for Key Variant Types: It can introduce both single nucleotide polymorphisms (SNPs) and small insertions/deletions (Indels), making it suitable for a wide range of validation scenarios.
    Community-Vetted and Robust: BAMSurgeon was developed and used by the organizers of the ICGC-TCGA DREAM Somatic Mutation Calling Challenge, making it a well-tested and trusted tool for creating benchmark datasets. It correctly handles complex read features like paired-end data and ensures the final BAM file is valid and ready for analysis.

3. The Syntax: Spiking Variants in BaseBuddy

The basebuddy spike command provides a powerful and user-friendly interface to BAMSurgeon, allowing you to spike variants into multiple BAM files in a single run.

Core Command Structure:
Bash

basebuddy spike [OPTIONS]

The spike command is driven by options and requires several key inputs to function correctly.

Key Options and Usage:

    --input-bam / -i: (Required, can be used multiple times) Path to a sorted and indexed input BAM file. Use this option once for each BAM you wish to process.
        Example: --input-bam sample1.bam --input-bam sample2.bam
    --reference / -r: (Required) Path to the reference FASTA genome that was used for the original alignment. It must be indexed with samtools faidx.
        Example: --reference /data/grch38.fa
    --snp-vcf: Path to a VCF file containing the SNPs to spike in. At least one of --snp-vcf or --indel-vcf must be provided.
        Example: --snp-vcf my_snps.vcf
    --indel-vcf: Path to a VCF file containing the Indels to spike in.
        Example: --indel-vcf my_indels.vcf
    --output-prefix / -p: A prefix for naming the output files. The final BAMs will be placed in a unique, timestamped subdirectory within the directory specified by the prefix.
        Example: --output-prefix results/spiked_run
    --vaf: The target Variant Allele Frequency for all spiked variants, expressed as a decimal. The default is 0.05 (5%).
        Example: --vaf 0.25
    --picard-jar: Path to the picard.jar executable, which is a required dependency for BAMSurgeon. Alternatively, you can set the BAMSURGEON_PICARD_JAR environment variable.
        Example: --picard-jar /tools/picard.jar
    --seed: An integer to use as a random seed for ensuring the simulation is reproducible.
        Example: --seed 123

Practical Example:

Let's spike SNPs from cohort_snps.vcf and Indels from cohort_indels.vcf into an existing file tumor_sample.bam at a VAF of 10%.
Bash

basebuddy spike \
    --input-bam tumor_sample.bam \
    --reference /path/to/grch38.fa \
    --snp-vcf cohort_snps.vcf \
    --indel-vcf cohort_indels.vcf \
    --output-prefix spiked_tumor \
    --vaf 0.10 \
    --picard-jar /path/to/picard.jar \
    --seed 42

Output:

The command creates a new directory (e.g., spike_variants_YYYYMMDD_HHMMSS/). Inside, you will find:

    Final BAM: A new, sorted BAM file named spiked_tumor_tumor_sample_final_sorted.bam.
    BAM Index: The corresponding .bai index file.
    Log Files: Detailed logs from BAMSurgeon (addsnv.log, addindel.log) that record which specific reads were modified.
    Manifest File: A manifest.json file summarizing all inputs, outputs, and parameters for the run.