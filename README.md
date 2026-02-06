# BISON

Brain tIsue SegmentatiOn pipeliNe - Accurate differentiation of brain tissue types from MR images using random forests and intensity/location priors.

## Overview

Accurate automated tissue segmentation is challenging due to variability in tissue intensity profiles caused by differences in scanner models, acquisition protocols, subject age, and presence of pathology. BISON addresses this challenge using a random forest classifier with intensity and location priors from T1-weighted images.

## Citation

If you use this software in your research, please cite:

> Dadar, M., & Collins, D. L. (2021). BISON: Brain tissue segmentation pipeline using T1‐weighted magnetic resonance images and a random forest classifier. *Magnetic Resonance in Medicine*, 85(4), 1881-1894. https://doi.org/10.1002/mrm.28502

See [CITATION.cff](CITATION.cff) for full citation details.

## Requirements

### Python Dependencies (managed with [uv](https://github.com/astral-sh/uv))
- Python >= 3.8
- numpy, SimpleITK, scikit-learn, joblib, matplotlib

### External Tools
This pipeline requires the [MINC Toolkit](https://bic-mni.github.io/) to be installed and available in PATH:
- `nii2mnc`, `mnc2nii` - Format conversion
- `bestlinreg_s2`, `nlfit_s` - Registration
- `mincresample`, `mincnlm` - Image processing
- `nu_correct`, `volume_pol` - Intensity normalization
- `minc_qc.pl` - Quality control visualization

## Quick Start

```bash
# Install uv (package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install Python dependencies
uv sync

# Run 3-class segmentation (CSF, GM, WM)
uv run python BISON.py -c RF -m Trained_Classifiers/ -o Outputs/ -t Temp_Files/ -e PT -n List.csv -p Trained_Classifiers/ -l 3

# Run 8-label segmentation
uv run python BISON_L8.py -c RF0 -m Pretrained_Library/ -o Outputs/ -t Temp_Files/ -e PT -n List.csv -p Pretrained_Library/ -l 8
```

## Usage

### Input CSV Format
```csv
Subjects,T1s,Masks,XFMs
S1,t1.mnc,mask.mnc,xfm.xfm
S2,/path/to/t2.nii,/path/to/mask.mnc,/path/to/transform.xfm
```

### Classification Modes
- **PT** (Pre-trained): Use existing classifiers for segmentation
- **TT** (Train-Test): Train on your data, segment new subjects
- **CV** (Cross-Validation): Validate performance on training data

### Examples

```bash
# Using pre-trained classifiers
uv run python BISON.py -c RF -m Trained_Classifiers/ -o Outputs/ -t Temp_Files/ -e PT -n List.csv -p Trained_Classifiers/ -l 3

# Train new model and segment test data
uv run python BISON.py -c RF -i TrainingData.csv -n TestData.csv -m Templates/ -o Outputs/ -t Temp_Files/ -e TT -l 3

# Cross-validation (requires manual labels)
uv run python BISON.py -c RF -i TrainingData.csv -m Templates/ -o Outputs/ -t Temp_Files/ -e CV -f 10 -l 3
```

## Links

- [Web version](https://nist.mni.mcgill.ca/tissue-classification/)
- [Publication](https://doi.org/10.1002/mrm.28502)

## License

Copyright (c) 2022 Mahsa Dadar
