# SONIC DNA
### Machine Learning-Based Music Genre Classification

## Project Overview
SONIC DNA is a supervised machine learning system
that classifies music into ten genres using audio
features extracted with Librosa.

## Dataset
GTZAN Music Genre Classification Dataset.

- 1,000 original audio recordings
- 999 successfully processed recordings
- 10 musical genres
- 29 extracted features per recording
- 799 training samples
- 200 testing samples

Dataset source:
https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification

## Methodology
The system extracts the following audio features:

- MFCC means and standard deviations
- Spectral centroid
- Zero-crossing rate
- Tempo

Two supervised learning algorithms are implemented:

- Random Forest
- Support Vector Machine (RBF kernel)

The SVM uses feature standardization through
a scikit-learn pipeline.

## Results

| Metric | Random Forest | SVM |
|---|---:|---:|
| Accuracy | 62.00% | 65.50% |
| Macro Precision | 62.56% | 66.68% |
| Macro Recall | 62.00% | 65.50% |
| Macro F1-score | 61.21% | 65.22% |

SVM achieved better overall performance on the
selected test split.

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

   pip install -r requirements.txt

3. Open the project notebook in Jupyter.
4. Restart the kernel and run all cells in order.

Internet access is required for the initial
dataset download.

## Code Organization

- Experiments 001-005: Audio processing prototype
- Experiments 006-007: Dataset acquisition
- Experiments 008-009: Feature extraction
- Experiment 010: Training and testing split
- Experiments 011-012: Model training
- Experiments 013-015: Evaluation and visualization
- Experiment 016: Genre prediction
- Experiments 017-018: Model and results export
- Experiments 019-020: Verification and dependencies

## Dependencies

See requirements.txt for exact package versions.

Main libraries:
NumPy, Pandas, Librosa, Scikit-learn,
Matplotlib, Seaborn, KaggleHub and Joblib.

## Limitations

One recording was excluded during feature extraction.
The models were evaluated using a single stratified
train-test split. Genre overlap, dataset limitations
and the selected features may affect generalization.

## Future Development

- Additional audio features
- Hyperparameter optimization
- Cross-validation
- Artist-independent evaluation
- Deep learning using audio spectrograms
