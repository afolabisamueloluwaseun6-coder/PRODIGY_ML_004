# Hand Gesture Classification Using EMG Data and SVM

## Overview

This repository contains a Python script for classifying hand gestures (rock, scissors, paper, ok) based on muscle activity data recorded from a MYO armband. The dataset, provided by the [Kaggle](https://www.kaggle.com/datasets/kyr7plus/emg-4?select=0.csv), includes Electromyography (EMG) readings from 8 sensors, with 8 consecutive readings per sample (64 features) and a gesture class label (0–3). The script uses a Support Vector Machine (SVM) with an RBF kernel to classify gestures, supporting applications like prosthetic control systems.

The goal is to predict one of four gesture classes (rock: 0, scissors: 1, paper: 2, ok: 3) from 64 EMG features, enabling mapping of muscle activity to prosthetic actions.

## Dataset

- **Source**: MYO armband recordings from [Kaggle](https://www.kaggle.com/datasets/kyr7plus/emg-4?select=0.csv).
- **Structure**: Four CSV files (`0.csv`, `1.csv`, `2.csv`, `3.csv`), each corresponding to a gesture class:
  - Rock (0), Scissors (1), Paper (2), Ok (3).
  - Each file contains 120 seconds of data at 200 Hz (40ms per sample).
  - Each row: 64 EMG features (8 sensors × 8 readings) + 1 label column.
- **Gestures**:
  - Rock: Fist gesture (class 0).
  - Scissors: Index and middle fingers extended (class 1).
  - Paper: Open hand (class 2).
  - Ok: Index finger touching thumb, other fingers spread (class 3).

## Requirements

- Python 3.8+
- Libraries:
  - pandas
  - numpy
  - scikit-learn

Install dependencies using:
```bash
pip install pandas numpy scikit-learn
```

## Usage

1. Download the dataset from the [Kaggle](https://www.kaggle.com/datasets/kyr7plus/emg-4?select=0.csv) repository or relevant source.
2. Extract the CSV files (`0.csv`, `1.csv`, `2.csv`, `3.csv`) 
3. Save the script as `emg_gesture_classification.py`.
4. Run the script:
   ```bash
   cd C:\Users\Admin\Desktop\task 2
   python emg_gesture_classification.py
   ```
5. The script will:
   - Load and combine the EMG data.
   - Preprocess and scale features.
   - Train an SVM classifier with an RBF kernel.
   - Evaluate accuracy and display a confusion matrix.
   - Save predictions to `emg_gesture_predictions.csv`.

## Code Explanation

The script (`emg_gesture_classification.py`) performs the following steps:

1. **Load Data**: Reads and combines four CSV files, assigning correct gesture labels (0–3).
2. **Preprocessing**: Splits data into features (64 EMG readings) and labels, then scales features using `StandardScaler`.
3. **Train-Test Split**: Splits data (80% train, 20% test) with stratification to maintain class balance.
4. **SVM Training**: Uses `SVC` with an RBF kernel for non-linear classification.
5. **Evaluation**: Computes test accuracy and confusion matrix to assess performance across gestures.
6. **Output**: Saves predictions to `emg_gesture_predictions.csv` with true and predicted gesture names.

## Model Choices

- **Feature Extraction**: Uses raw EMG readings (64 features) as input, as they directly represent muscle activity.
- **SVM with RBF Kernel**: Chosen for its ability to handle non-linear relationships in EMG data, improving classification over linear SVM.
- **Preprocessing**: Feature scaling ensures SVM convergence and performance.

## Expected Output

- Console output:
  - Progress messages (e.g., "Loading EMG data...", "Training SVM...").
  - Test accuracy (e.g., `Test Accuracy: 0.XXXX`).
  - Confusion matrix showing classification performance per gesture.
- File output:
  - `emg_gesture_predictions.csv`: Contains `True_Gesture` and `Predicted_Gesture` columns (e.g., "rock", "scissors").

## Performance

- **Accuracy**: Expected to be high (80–95%) due to controlled recording conditions and distinct muscle patterns for each gesture.
- **Limitations**: Performance may degrade if gestures are performed inconsistently or if data from different users is used (due to muscle variability).

## Potential Improvements

- **Feature Engineering**: Extract additional features (e.g., time-domain statistics, frequency-domain features) to enhance classification.
- **Hyperparameter Tuning**: Optimize SVM’s `C` and `gamma` parameters using grid search.
- **Cross-Validation**: Implement k-fold cross-validation for robust evaluation.
- **Alternative Models**: Explore neural networks or Random Forests for potentially better performance.
- **Real-Time Application**: Integrate with the [Kaggle](https://www.kaggle.com/datasets/kyr7plus/emg-4?select=0.csv) app for prosthetic control.

## Dataset Notes

- Ensure the CSV files are in `C:\Users\Admin\Desktop\task 2\emg_data\`. Update `data_dir` if located elsewhere.
- The dataset assumes consistent recordings from one user’s right forearm. Generalization to other users may require additional preprocessing or user-specific models.

## Inspiration

This project aligns with the https://www.kaggle.com/datasets/kyr7plus/emg-4?select=0.csv  vision of creating open-source prosthetic control systems. Accurate gesture classification from EMG data can enable precise control of prosthetic limbs, improving quality of life for amputees.

## License

MIT License. Feel free to use, modify, and distribute.
```

### Notes
- **Dataset Path**: Update `data_dir` in the script if the CSV files are not in `C:\Users\Admin\Desktop\task 2\emg_data\`.
- **Performance**: The RBF kernel is used to capture non-linear patterns in EMG data, but you can experiment with `LinearSVC` for faster training or adjust `C` for regularization.
- **Evaluation**: The confusion matrix helps identify which gestures (e.g., rock vs. ok) are confused, guiding marketing or prosthetic application strategies.
- **Alignment with Goal**: The code and documentation focus on classifying gestures for prosthetic control, directly supporting the dataset’s purpose.
