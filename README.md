# IDP-Fuse: code and data splits

Files for the paper "IDP-Fuse: Invertible Wavelet Fusion with a Lightweight Denoising Prior for MRI-CT, MRI-PET and MRI-SPECT Images" (ICEEICT 2027).

- `release_<TASK>_pairs_cases_folds.csv`: every image pair used, with its file key in the Kaggle copy, slice number, pseudo-case, test fold and MD5 checksums (MRI, then second image, joined).
- `release_<TASK>_removed_duplicates.csv`: byte-identical pairs that were removed, and the pair that was kept.
- `splits_<TASK>.json`: training, validation and test pairs of each fold.
- `IDP_Fuse_experiments.ipynb`: model, training and evaluation code. Set `TASK` in the first code cell and run on Kaggle with GPU T4 x2 and Internet on.

Images are not included. They come from the Kaggle dataset `noamaanabdulazeem/havard-medical-image-fusion-datasets`, a copy of the Harvard Whole Brain Atlas.
