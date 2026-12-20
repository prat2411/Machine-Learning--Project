# Artificial Neural Network: Bank Customer Churn

Predicting which bank customers will leave, with a small neural network built in TensorFlow/Keras.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [artificial_neural_network.ipynb](artificial_neural_network.ipynb) | `Churn_Modelling.csv` (10,000 customers) | Predict whether a customer leaves the bank (`Exited` = 1) | ~86% |

## What the notebook does

**Data preprocessing**
1. Uses 10 features: credit score, country, gender, age, tenure, balance, number of products, has a credit card, active member and estimated salary. Row number, customer ID and surname are dropped.
2. Label-encodes `Gender` and one-hot encodes `Geography` (France, Spain, Germany).
3. Splits the data 80/20 and scales every feature with `StandardScaler`.

**The network**

| Layer | Units | Activation |
|---|---|---|
| Hidden 1 | 6 | ReLU |
| Hidden 2 | 6 | ReLU |
| Output | 1 | Sigmoid |

It's compiled with the Adam optimizer and binary cross-entropy loss, then trained for 100 epochs with a batch size of 32.

**Predictions**
- A single customer from France with a credit score of 600, aged 40, with a $60,000 balance: the model predicts they **stay**.
- The full test set, followed by a confusion matrix and accuracy.

## Results

Confusion matrix on the 2,000 test customers:

|  | Predicted stays | Predicted leaves |
|---|---|---|
| **Actually stayed** | 1,491 | 104 |
| **Actually left** | 181 | 224 |

That's an accuracy of **85.75%**. The weights start at random values, so the result moves a little between runs. Your Colab run reached 85.95%. About 80% of customers stay, so the model clearly beats the 80% you'd get by always guessing "stays".

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt tensorflow
jupyter notebook
```

Training takes about a minute on a CPU.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
