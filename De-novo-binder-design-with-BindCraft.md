## _De novo binder design with BindCraft_

BindCraft is a computational pipeline that uses a structure of your target protein to generate a set of _de novo_ designed binders. BindCraft was written to minimise user intervention and enable robust and automated design generation. Below we describe several best practices when running BindCraft, answer frequently asked questions, as well as provide running and troubleshooting tips.

***

## _Installation_
BindCraft runs only on **Linux-based systems** and requires either conda or mamba packet manager to be installed. It can then be installed using a simple bash script, which creates a new conda environment with all required packages. During installation it is recommended to directly specify the necessary CUDA version. **Majority of installation problems are caused by version inconsistencies between JAX and other packages**, which needs to be addressed on each hardware system individually. If there are problems with conda environment activation, the path to the environment can be manually specified in the run script. 

BindCraft utilizes several software packages for design generation, notably ColabDesign, ProteinMPNN, and PyRosetta. **Commercial users have to obtain a license for installing and using PyRosetta.** BindCraft was intended to run on an HPC cluster with Slurm job scheduling, however can easily be run on local installations using the provided bash or python script. 

## _Hardware considerations_
BindCraft requires a **CUDA-compatible NVIDIA GPU** to run. Alternatively, the code can be run using a Google Colab notebook, however we note that it runs approximately 10-times slower even with high end GPUs compared to a local installation with the same hardware. Ideal GPUs for running BindCraft include L40, V100, A100, or H100. The limiting factor for design generation is the GPU memory size. The required memory scales semi-linearly with the number of residues in the input PDB plus the size of the binder. For reference, a 32 Gb card can fit about 550 residues (target + binder), an 80 Gb card can fit about 950 residues. Due to the underlying AlphaFold2 code, BindCraft cannot be parallelised across multiple GPUs. However, **multiple instances of BindCraft jobs can be run on multiple GPUs**, with job outputs into the same output folder to speed up design sampling.

A few terabytes of storage are recommended to store the model weights (5.3 Gb) and BindCraft structural model outputs. To save storage space, one can disable the output of analysis plots and animations, which comprise the majority of data generated. Generally, only one CPU core is required to run the script. There is no strict requirement for RAM size, however we recommend at least 40 Gb, as sometimes either model compilation of certain PyRosetta features can cause out of memory errors, particularly for large complexes.

## _Getting started_
To run BindCraft, the user selects a structure (experimental or predicted) in the PDB format as input, the size range of desired binders, and the number of final selected designs required. The user can additionally specify desired “hotspots”: residues on the target protein to be engaged by the binder. If no hotspots are defined, the pipeline will select an optimal binding mode based on multiple design criteria. More information regarding target preparation and hotspot selection is described in the section below. 

After launching the script, BindCraft will run and perform all operations automatically until either the desired number of binders passing computational filters have been generated, or the design success rates are too low and the script terminates prematurely to avoid wasting computational resources. To accelerate the generation of designs, multiple instances of the same job can be launched into the same output folder. One should monitor the binders being generated throughout the design process, by looking at models inside of the Accepted folder. For instance, unsuitable designs (wrong target site, suboptimal fold, etc.) can be removed from the foldering during the design process, so that they are not considered for the final ranking and design count. Alternatively, one can end the design process early, by first killing all design jobs, setting the desired number of designs to a lower number than present in the Accepted folder, and running a single instance of the job to initiate reranking of the designs.

The **optimal size of BindCraft-generated binders is between 60 and 180 amino acids**, which results in traditionally folded and globular binders. The maximum size of reliably generated binders is currently 250 amino acids. BindCraft can also generate **peptide binders in the range of 8-25 amino acids**, which don’t have traditional hydrophobic and packed cores. Technically, the pipeline can generate peptides as short as 4 amino acids, but we almost never observe such peptides passing computational filters. For the generation of peptides, the advanced peptide settings and peptide filters need to be applied. We observed that success rates for certain targets can be length-dependent, therefore we recommend trying first a wide range of binder sizes, and subsequently to narrow it down after observing which size ranges commonly pass computational filters.

The default design settings and filters have been extensively optimized to apply to a wide variety of targets, generally we recommend running only those to achieve highest experimental success rates. We recommend monitoring the Accepted folder for a few hours and if no designs are passing filters it is probably worth changing the input PDB, hotspots, or selecting a different set of settings as described in sections below. The main difference in success rates will stem from the type of target input PDB being used (prediction vs experimental, different trimmings, different hotspots, etc.), therefore we recommend trying different types of input structures first to see which result in successful designs. 

The speed at which designs are generated is determined by the overall size of the complex (number of amino acids in the target PDB + binder size being sampled), as well as the GPU type. For example, H100 is about 4 times faster than an A100 GPU. For reference, a 900 residue trajectory takes about 2-3 hours to be generated on an H100, while a 250 residue trajectory takes about 5 minutes. **“Easy” targets require the sampling of only about 100 individual trajectories to get a sufficient number of designs passing computational filters, while difficult targets could require anywhere from 1000 to 10000 trajectories to be generated.** In silico success rates for peptide designs are expected to be around 5-10 times lower. Accounting for the sampling speed, the design process can take anywhere from a few hours to several weeks on a single GPU, depending on the difficulty of the target and the size of the complex being generated. It is also entirely possible that no designs will pass computational filters for certain difficult targets or particular target sites.

## _Under the hood_
WIP

## _Target preparation & Hotspot selection_
WIP

## _Advanced settings_
WIP

## _Filtering_
BindCraft utilizes a range of filters, based on deep learning metrics as predicted by AlphaFold2, as well as PyRosetta physics-based metrics. Generally we find the set of default filters to be very robust and **do not recommend changing or relaxing it**, the exception being the use of peptide filters for peptide design. Another exception is disabling or relaxing the “Binder_RMSD” filter, which compares the backbone deviation of the binder in complex with the target protein and the binder alone. Higher RMSD might be desired for more conformationally flexible binders or peptides with induced fit. We consider the pLDDT, i_pTM and i_pAE AlphaFold2 filters to be most discriminative. However, we caution that **NONE of the current computational metrics are predictive of affinity** in any way.

## _Design selection_
WIP

## _Troubleshooting & common questions_
* **Mismatched number of atoms during alignment**
`Check that your input target PDB does not have partial residues or orphan atoms left over from target trimming.`

* **Binder does not target the intended hotspot**
This is both a bug and a feature. The hotspot (contact) loss is only a part of the composite design function, and a successful design has to satisfy multiple criteria to be accepted, including the confidence of prediction. If the model determines there is a more suitable binding site in the area and it provides significantly better computational scores, it will place the binder there. This is an intended functionality, as it disallows forcing binders into unfavourable sites. If the targeting of a particular site is still desired, one can either do a more forceful trimming of the target, mutating the preferred site to lysines, or including a binder covering the site in the input model. Alternatively, in some cases, “_hardtarget” settings with initial guess prediction can help to correct this.