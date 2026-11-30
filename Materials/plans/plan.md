# Implementation Plan

## Project context
This repository is a machine-learning teaching project, with the main implementation examples in Jupyter notebooks rather than a traditional application codebase. The relevant work is concentrated in:

- [lecture-notebooks/ML/ML_Penguin_Classifier_pipeline.ipynb](../lecture-notebooks/ML/ML_Penguin_Classifier_pipeline.ipynb) — the reference pipeline notebook for classification
- [lecture-notebooks/ML/ML_Penguin_Classifier.ipynb](../lecture-notebooks/ML/ML_Penguin_Classifier.ipynb) — a simpler teaching example
- [lecture-notebooks/ML/ML_intro_1.ipynb](../lecture-notebooks/ML/ML_intro_1.ipynb) — introductory ML content
- [my-work/ML_Iris.ipynb](../my-work/ML_Iris.ipynb) — the task notebook to complete
- [data/datasets/penguins.csv](../data/datasets/penguins.csv) and [data/datasets/iris.csv](../data/datasets/iris.csv) — datasets used in the notebooks
- [lecture-notebooks/00_Setup.md](../lecture-notebooks/00_Setup.md) — environment setup instructions

## Goal
Complete the Iris exercise in [my-work/ML_Iris.ipynb](../my-work/ML_Iris.ipynb) by following the same structure as the penguin classification pipeline, then verify the model and document the results.

## Planned implementation
1. Setup and environment
   - Confirm the Python environment is active and dependencies are installed from [requirements.txt](../requirements.txt).
   - Reuse the workflow from [lecture-notebooks/00_Setup.md](../lecture-notebooks/00_Setup.md) if needed.

2. Data loading and validation
   - Load the Iris dataset from the provided source or local CSV.
   - Inspect the schema, feature names, target column, and missing values.
   - Check class balance before splitting.

3. Train/test split and preprocessing
   - Select features and target columns similar to the penguin example.
   - Use train/test splitting with a fixed random state.
   - Build a StandardScaler + k-NN pipeline as in the penguin classifier template.

4. Model training and evaluation
   - Fit the pipeline on the training data.
   - Evaluate using accuracy, classification report, and confusion matrix.
   - Compare the performance against the teaching examples and note any issues.

5. Hyperparameter tuning
   - Tune k, weights, and distance metric using GridSearchCV.
   - Measure generalisation using the hold-out test set.
   - Record the best parameters and the resulting accuracy.

6. Data visualisation
   - Plot class distributions and feature relationships.
   - Add at least one relevant visualisation (scatter plot, pairplot, or confusion matrix) to support the analysis.

7. Documentation and wrap-up
   - Fill in the empty markdown/code cells in the Iris notebook.
   - Summarise the workflow and interpretation of results.
   - Optionally save the trained model using joblib if the task requires reuse outside the notebook.

## Deliverables
- A completed, runnable Iris notebook
- A model pipeline with preprocessing and k-NN classification
- A short evaluation summary with key metrics and observations

## Open questions for clarification
- Should the task focus only on completing the Iris notebook in [my-work/ML_Iris.ipynb](../my-work/ML_Iris.ipynb), or do you also want the penguin pipeline notebook extended/cleaned up?
- Do you want the implementation kept as a notebook-only exercise, or do you also want a saved model artifact (for example via joblib)?
- Should I prioritise finishing the exercise exactly as shown in the lecture template, or should I also add extra experiments such as tuning, feature ablations, and report writing?

## Recommended implementation path
Prioritise the Iris notebook first because it is explicitly marked as the exercise, and use the penguin pipeline notebook as the template. Once that is complete, any additional experiments can be added if they are required by the assignment.

