This article describes the scientific rationale for spiking variants into sequencing data, the selection of BAMSurgeon as the underlying tool, and the syntax for using the basebuddy spike command.

1. The Science: Why Spike-In Variants?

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

Wiki Article: Mutational Signature Simulation with BaseBuddy

This article introduces the concept of mutational signatures, explains the choice of SigProfilerSimulator as the simulation tool, and details the syntax for the basebuddy signature command.
1. The Science: Understanding Mutational Signatures

A mutational signature is a distinct pattern of mutations left in the genome by a specific mutagenic process. Throughout a cell's life, its DNA is damaged by various factors, including endogenous processes (e.g., DNA replication errors) and exogenous exposures (e.g., UV light, tobacco carcinogens). Each of these processes creates a unique "scar" on the genome.

Signatures are defined by the type of mutation and its immediate sequence context. For the most common single base substitutions (SBS), this includes:

    Substitution Type: There are six classes of substitution (C>A, C>G, C>T, T>A, T>C, T>G).
    Sequence Context: The bases immediately 5′ and 3′ to the mutated base. This creates a 96-channel profile (6 substitution types × 4 possible 5' bases × 4 possible 3' bases).

The Catalogue of Somatic Mutations in Cancer (COSMIC) has curated a reference set of signatures observed in human cancers. For example:

    SBS1: A clock-like signature linked to the aging process (deamination of 5-methylcytosine).
    SBS4: Strongly associated with DNA damage from tobacco smoke.
    SBS7: A characteristic signature caused by damage from ultraviolet (UV) light.

Why simulate these signatures? 🧬

    Benchmark Analysis Tools: Researchers build complex algorithms to identify which mutational signatures are active in a tumor. Simulating a genome with a known combination of signatures (e.g., 70% SBS1 and 30% SBS7) is the only definitive way to test and validate these tools.
    Study Mutagenesis: By simulating a signature's activity on a real genome, researchers can investigate how genomic features (like transcription or replication timing) influence where mutations occur.
    Create Realistic In Silico Models: For cancer research, starting with a genome that carries clinically relevant mutational burdens provides a far more realistic model than using a pristine reference genome.

2. The Tooling Selection: Why SigProfilerSimulator?

BaseBuddy integrates SigProfilerSimulator, a component of the SigProfiler suite, which is widely regarded as the gold standard for mutational signature analysis.

    Biologically Realistic Placement: SigProfilerSimulator does not just randomly place mutations. It accounts for the actual frequency of trinucleotide contexts in the provided reference genome, ensuring that the simulated mutations are introduced in a biologically plausible manner.
    Canonical Signature Definitions: The tool is developed and maintained by a leading group in the field of signature analysis, ensuring it uses the most up-to-date and canonical COSMIC signature definitions.
    Versatility: It can simulate single base substitutions (SBS), doublet base substitutions (DBS), and small insertions/deletions (ID) using either the established COSMIC signatures or custom-defined signature profiles.
    Standard VCF Output: It generates a Variant Call Format (VCF) file, the universal standard for storing genetic variations. This output can be used directly as an input for variant annotation, analysis, or as a truth set for benchmarking a variant caller.

3. The Syntax: Simulating Signatures in BaseBuddy

The basebuddy signature command provides a clean interface to generate a VCF file containing mutations that collectively match a chosen mutational signature.

Core Command Structure:
Bash

basebuddy signature [REFERENCE] [OPTIONS]

    REFERENCE: (Required) The reference genome to use as a basis for simulation. This can be a standard name recognized by the tool (e.g., GRCh38, GRCh37) or a path to a custom FASTA file.

Key Options and Usage:

    --sig-type: (Required) The type of signature to simulate. Must be SBS, DBS, or ID.
        Example: --sig-type SBS
    --num-mutations / -n: (Required) The total number of mutations to generate.
        Example: --num-mutations 5000
    --outdir / -o: The directory where output files will be saved.
        Example: --outdir ./sbs4_simulation
    --sample-id: A name for the simulated sample, which is used in the output VCF and file names.
        Example: --sample-id Smoker_Lung_Tumor
    --sig-profile: The specific signature(s) to use, referencing the COSMIC database (e.g., SBS4). If not provided, a random mixture of all known signatures for the chosen type is simulated.
        Example: --sig-profile SBS4

Practical Example:

Let's simulate a VCF for a sample named "Patient_UV_Exposure" containing 1,500 mutations consistent with the UV light signature (SBS7) on the GRCh38 human genome.
Bash

basebuddy signature GRCh38 \
    --sig-type SBS \
    --num-mutations 1500 \
    --sig-profile SBS7 \
    --sample-id Patient_UV_Exposure \
    --outdir ./uv_sim_output

Output:

The command creates a directory structure within ./uv_sim_output/ (e.g., SBS/Patient_UV_Exposure/). This directory will contain:

    VCF File: Patient_UV_Exposure_signatures.vcf. This is the main output, containing the genomic coordinates and details for the 1,500 simulated mutations.
    Supporting Files: Plots and summary tables generated by SigProfilerSimulator that visualize the resulting mutational profile, confirming it matches the requested signature.