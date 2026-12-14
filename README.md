# Spectral Constraint Tracking (SCT)

This repository contains the implementation of **Spectral Constraint Tracking (SCT)**, a constraint-driven optimization framework for threshold-level demographic parity in deep neural networks.

The code accompanies the paper:

**Spectral Constraint Tracking for Threshold-Level Demographic Parity in Deep Neural Networks**

The repository provides the complete experimental implementation, including model training, spectral constraint tracking, fairness evaluation, and plot generation across six benchmark datasets.

## Repository Contents

The repository contains six Jupyter notebooks, one for each experimental dataset. Each notebook includes the complete code required to reproduce the corresponding experiments and generate the plots reported in the paper.

| Notebook | Dataset | Data type |
|---|---|---|
| `FairFace.ipynb` | FairFace | Image |
| `UTKFace.ipynb` | UTKFace | Image |
| `ACS_Income.ipynb` | ACS Income | Tabular |
| `Adult.ipynb` | Adult | Tabular |
| `COMPAS.ipynb` | COMPAS | Tabular |
| `CivilComments.ipynb` | CivilComments | Text |

The notebooks include:
- Dataset loading and preprocessing.
- Model initialization and training.
- Spectral constraint tracking and fairness updates.
- Evaluation of threshold-level statistical parity.
- Computation of Wasserstein-1 distance and other reported metrics.
- Generation of the experimental plots.

## Dataset Preparation

The datasets are not all included in this repository because of their size. Please download the required datasets using the links provided in the paper.

**Preprocessed datasets included in the repository**

The preprocessed versions of the Adult and COMPAS datasets are provided in the `dataset/` directory. These are the versions used in the corresponding experiments.

**Datasets requiring separate download**

The remaining datasets (FairFace, UTKFace, ACS Income, and CivilComments) must be downloaded separately using the sources linked in the paper.

After downloading a dataset, place it in an appropriate local directory. The corresponding notebook contains a designated cell where you can specify the dataset directory.

For example:

```python
DATASET_DIR = "/path/to/your/dataset"
```

Update this path to match your local directory before running the notebook. The required directory structure and file paths should follow the loading instructions in the respective notebook.


## Running the Experiments

1. Download the required datasets using the links provided in the paper.

2. Extract the downloaded datasets and organize them locally.

3. Open the notebook corresponding to the dataset you want to reproduce.

4. Locate the dataset path configuration cell and update it to point to your local dataset directory.

5. Execute the notebook cells sequentially.

Each notebook contains the complete experimental pipeline for its respective dataset, including training, evaluation, and visualization. No separate implementation files are required to run the experiments.

## Reproducibility

The notebooks are provided to facilitate reproduction of the experimental results presented in the paper. Each notebook contains the code for the complete dataset-specific experiment, including the generation of the corresponding plots.

For reproducibility, please ensure that:
- The dataset version and preprocessing correspond to those used in the experiments.
- The dataset paths are correctly configured.
- The notebook cells are executed in their intended order.
- The required Python packages and computational environment are available.

The generated plots and evaluation results can be compared with the corresponding figures and results reported in the paper.


## Notes

- The repository is intended to provide the complete experimental code for the six benchmark datasets considered in the paper.
- Large datasets are not redistributed through this repository; please obtain them from the sources referenced in the paper.
- The Adult and COMPAS notebooks use the preprocessed dataset versions provided in the repository.
