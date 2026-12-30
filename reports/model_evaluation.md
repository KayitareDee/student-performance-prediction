# Model Evaluation Report

## Project
Student Academic Performance Prediction System

## Dataset and evaluation approach
The notebook uses the UCI Student Performance Mathematics dataset. The final grade (`G3`) is converted into three target categories:
- Needs Support: 0–9
- Developing: 10–13
- Strong: 14–20

The final grade (`G3`) is excluded from the input features to avoid directly giving the target answer to the model. Earlier grades (`G1` and `G2`) remain among the predictors.

The notebook uses a stratified train/test split with 80% of records for training and 20% for testing, then trains a Random Forest classifier.

## Result recorded from the Colab run
- **Test accuracy:** 0.861 (86.1%)

This means that 86.1% of the records in the held-out test set were classified correctly in this run.

## Interpretation and limitations
This is a result from one train/test split, not proof that the model will achieve the same accuracy on other schools or future learners. Accuracy alone does not show how well each category is predicted, so the classification report and confusion matrix in the notebook should also be reviewed. The dataset is limited in size and context, and historical patterns may contain bias.

The model is an educational prototype only. It should not be used to make consequential decisions about real students without local validation, privacy safeguards, teacher oversight, and careful fairness assessment.

## Next evaluation improvements
1. Record the per-class precision, recall, and F1-score from the notebook output.
2. Compare the Random Forest with a simpler baseline classifier.
3. Use cross-validation and tune model settings.
4. Test the model on appropriately collected data from a different school before considering any real-world use.
