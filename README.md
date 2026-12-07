# DuREN

This repository accompanies **Asymmetric integration of coarse and dense spatiotemporal evidence for task-evoked and resting-state EEG decoding**.

DuREN separates temporal filtering from evidence retention and integrates contextualized dense evidence through anchored residual refinement for EEG decoding. A shared temporal filter bank supports asymmetric integration of a coarse predictor and a dense evidence pathway.

## Network Architecture

DuREN comprises four main components:

1. **Shared multi-scale temporal analysis:** A shared temporal filter bank extracts EEG responses at multiple temporal scales.
2. **Coarse evidence pathway:** Filter-conditioned spatial projection and coarse temporal aggregation provide an anchor prediction.
3. **Dense evidence pathway:** Joint scale–channel projection, overlapping temporal retention, and local–global context organize dense EEG evidence.
4. **Anchored refinement:** A class-centered residual refines the coarse prediction. Training first establishes the coarse predictor and then learns the dense correction while keeping the coarse predictor fixed.

## Requirements

- Python 3.9.23
- PyTorch 1.13.1
- CUDA 11.6
- NumPy 1.24.4
- MNE 1.8.0

## Datasets

- [BCI Competition IV 2a and 2b](https://www.bbci.de/competition/iv/): motor imagery EEG.
- [High Gamma Dataset (HGD)](https://web.gin.g-node.org/robintibor/high-gamma-dataset/): executed-movement and rest EEG.
- [ADFTD](https://openneuro.org/datasets/ds004504): resting-state EEG. ADFTD-Binary refers to the Alzheimer's disease and healthy-control subset used in this study.

## Citation

The DuREN publication citation and DOI will be added upon publication.

## License

This project is released under the [PolyForm Noncommercial License 1.0.0](LICENSE) for academic and non-commercial research use.

Commercial use, including use in commercial products, services, or commercial deployment in clinical settings, is not permitted without prior written permission from the relevant copyright holders.

If you use DuREN in your research, please cite our paper. Citation details will be added upon publication.

Third-party code remains subject to its original license terms and copyright notices.

## Acknowledgments

We thank the authors of the following models for making their implementations publicly available:

- [EEGNet](https://github.com/vlawhern/arl-eegmodels)
- [ShallowConvNet and DeepConvNet (DCNN)](https://github.com/vlawhern/arl-eegmodels)
- [FBCNet](https://github.com/ravikiran-mane/FBCNet)
- [FACT-Net](https://github.com/Ktn1ga/EEG_FACT)
- [ADFCNN](https://github.com/UM-Tao/ADFCNN-MI)
- [MSVTNet](https://github.com/SheepTAO/MSVTNet)
- [TMSA-Net](https://github.com/Whit3Zhao/TMSA-Net)
- [DBConformer](https://github.com/wzwvv/DBConformer)
- [MSCFormer](https://github.com/snailpt/MSCFormer)

Selected baseline implementation files are adapted from the [DBConformer benchmark repository](https://github.com/wzwvv/DBConformer); other implementations are adapted from or reproduced based on their corresponding original implementations.
