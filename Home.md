# Welcome to the SMC-for-SMX wiki!

Here we will demonstrate the step-by-step analysis using diffraction patterns of hen egg white lysozyme microcrystals collected at the Advanced Photon Source. The dataset is graciously provided by the authors of [Martin-Garcia et al. (2017)](https://journals.iucr.org/m/issues/2017/04/00/it5011/index.html)

The analysis consists of four main steps:

1. [Initialization](https://github.com/ssrl-px/EMC-for-SMX/wiki/Initialization)
2. [Data Reduction](https://github.com/ssrl-px/EMC-for-SMX/wiki/Data-reduction)
3. [EMC reconstruction](https://github.com/ssrl-px/EMC-for-SMX/wiki/EMC-reconstruction)
4. [Resolution estimation](https://github.com/ssrl-px/EMC-for-SMX/wiki/Resolution-estimation)

For the test dataset, the data reduction step can be skipped for those who would like to try an EMC reconstruction immediately. This can be done by downloading the reduced data provided by us, which is described in [Skipping Data Reduction](https://github.com/ssrl-px/EMC-for-SMX/wiki/Data-reduction#skipping-data-reduction)

The workflow of the analysis is shown below:


<img src="https://github.com/ssrl-px/EMC-for-SMX/blob/master/images/smx-workflow.png" width="600"/>

***


The files and modules relevant to the analysis include:

1. `config.ini`: configuration file that records the reconstruction parameters.
1. `init-recon.py`: python script that initializes the reconstruction.
1. `aux`: directory that stores auxiliary files.
1. `make-detector`: maps detector pixels to reciprocal space.
1. `make-background:` generates pixel-wise background estimates and identifies Bragg peak candidates.
1. `make-powder`: generates pseudo-powder patterns.
1. `make-quaternion`: generates rotation samples.
1. `orient-peak`: finds probable orientations for each data frame.
1. `reduce-data`: converts data to the format used by the EMC algorithm.
1. `make-Ematrix`: creates mapping between Bragg peaks and detector pixels at different orientations.
1. `low-res-emc`: low-resolution reconstruction using the standard EMC algorithm.
1. `rej-frames`: rejects frames with no or multiple crystals.
1. `setup-local`: creates the necessary files for the high-resolution reconstruction.
1. `local-update`: high-resolution reconstruction using the local update scheme of the EMC algorithm.
1. `cal-CC`: splits data into two halves to implement two independent reconstructions to calculate the correlation coefficient, CC*.