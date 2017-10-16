Page for discussing interfaces that might be worth upstreaming into nipype:

| Interface | Difficulty | Comments |
|-----------|------------|----------|
| [images.Reorient](https://github.com/poldracklab/fmriprep/blob/19b79ac8e6d1e05aaec37637e0513d1b89be8d7f/fmriprep/interfaces/images.py#L282-L311) | Easy | Would add ability to select target orientation |
| [images.InvertT1w](https://github.com/poldracklab/fmriprep/blob/master/fmriprep/interfaces/images.py#L364-L396) | Drop-in | Seems desirable since inverting images for cross-modal registration is a thing |
| [itk.FUGUEvsm2ANTSwarp](https://github.com/poldracklab/fmriprep/blob/19b79ac8e6d1e05aaec37637e0513d1b89be8d7f/fmriprep/interfaces/itk.py#L160-L223) | Easy | Converting warps seems like a good contribution |
| [nilearn.MaskEPI](https://github.com/poldracklab/fmriprep/blob/master/fmriprep/interfaces/nilearn.py#L25-L70) | Drop-in | Straightforward nipype interface to a nilearn function - easy to justify |