## _De novo binder design with BindCraft_
BindCraft is a computational pipeline that uses a structure of your target protein to generate a set of _de novo_ designed binders. BindCraft was written to minimise user intervention and enable robust and automated design generation. Below we describe several best practices when running BindCraft, answer frequently asked questions, as well as provide running and troubleshooting tips.

## _Installation_
BindCraft runs only on **Linux-based systems** and requires either conda or mamba packet manager to be installed. It can then be installed using a simple bash script, which creates a new conda environment with all required packages. During installation it is recommended to directly specify the necessary CUDA version. Majority of installation problems are caused by version inconsistencies between JAX and other packages, which needs to be addressed on each hardware system individually. If there are problems with conda environment activation, the path to the environment can be manually specified in the run script. 

BindCraft utilizes several software packages for design generation, notably ColabDesign, ProteinMPNN, and PyRosetta. **Commercial users have to obtain a license for installing and using PyRosetta.** BindCraft was intended to run on an HPC cluster with Slurm job scheduling, however can easily be run on local installations using the provided bash or python script. 

## _Hardware considerations_
BindCraft requires a **CUDA-compatible NVIDIA GPU** to run. Alternatively, the code can be run using a Google Colab notebook, however we note that it runs approximately 10-times slower even with high end GPUs compared to a local installation with the same hardware. Ideal GPUs for running BindCraft include L40, V100, A100, or H100. The limiting factor for design generation is the GPU memory size. The required memory scales semi-linearly with the number of residues in the input PDB plus the size of the binder. For reference, a 32 Gb card can fit about 550 residues (target + binder), an 80 Gb card can fit about 950 residues. Due to the underlying AlphaFold2 code, BindCraft cannot be parallelised across multiple GPUs. However, multiple instances of BindCraft jobs can be run on multiple GPUs, with job outputs into the same output folder to speed up design sampling.

A few terabytes of storage are recommended to store the model weights (5.3 Gb) and BindCraft structural model outputs. To save storage space, one can disable the output of analysis plots and animations, which comprise the majority of data generated. Generally, only one CPU core is required to run the script. There is no strict requirement for RAM size, however we recommend at least 40 Gb, as sometimes either model compilation of certain PyRosetta features can cause out of memory errors, particularly for large complexes.

## _Getting started_
WIP

## _Under the hood_
WIP

## _Target preparation & Hotspot selection_
WIP

## _Advanced settings_
WIP

## _Filtering_
WIP

## _Design selection_
WIP

## _Troubleshooting & common questions_
WIP