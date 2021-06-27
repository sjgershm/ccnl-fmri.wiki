Welcome to the ccnl-fmri wiki!

The following toolboxes must be downloaded and added to the Matlab path (including all subfolders):
- [SPM12](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/)
- [bspmview](http://www.bobspunt.com/bspmview/)

The fMRI analysis pipeline consists of the following modular steps:

1. [Create structure containing info about your experiment](https://github.com/sjgershm/ccnl-fmri/wiki/Creating-the-EXPT-structure).

2. [Run preprocessing](https://github.com/sjgershm/ccnl-fmri/wiki/Preprocessing).

3. [Preprocessing quality control (head motion and coregistration)](https://github.com/sjgershm/ccnl-fmri/wiki/Preprocessing-quality-control).

4. [Fit general linear model](https://github.com/sjgershm/ccnl-fmri/wiki/Fit-general-linear-model).

5. [Construct contrasts and perform group-level analysis](https://github.com/sjgershm/ccnl-fmri/wiki/Contrasts-and-group-level-analysis).

6. [Visualize results](https://github.com/sjgershm/ccnl-fmri/wiki/Visualizing-results).

For examples of using the pipeline in practice, see the README for:
- [Uncertainty and exploration fMRI study](https://github.com/tomov/Exploration-Data-Analysis) ([paper](https://www.nature.com/articles/s41467-020-15766-z))
- [Video game fMRI study](https://github.com/tomov/VGDL-fMRI-Data-Analysis)