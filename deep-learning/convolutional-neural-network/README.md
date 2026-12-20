# Convolutional Neural Network: Cats vs. Dogs

Classifying photos as a cat or a dog with a CNN built in TensorFlow/Keras.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [convolutional_neural_network.ipynb](convolutional_neural_network.ipynb) | Cats and dogs images (8,000 training, 2,000 test) | Tell whether a photo shows a cat or a dog | 78.7% |

## Getting the data

The 10,000 images are about 240 MB, which is too big for this repo. The notebook's **Getting the dataset** cell downloads them from a public mirror of the course materials into a `dataset/` folder the first time you run it:

```
dataset/
├── training_set/   cats/ (4,000)  dogs/ (4,000)
├── test_set/       cats/ (1,000)  dogs/ (1,000)
└── test_image/     sample images for a single prediction
```

## What the notebook does

**Image preprocessing**
- Training images are rescaled to 0–1 and augmented with random shear, zoom and horizontal flips, which helps the model generalize.
- Test images are only rescaled.
- All images are resized to 64×64 and fed in batches of 32.

**The network**

| Layer | Details |
|---|---|
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPool2D | 2×2 |
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPool2D | 2×2 |
| Flatten | |
| Dense | 128 units, ReLU |
| Dense (output) | 1 unit, sigmoid |

It's compiled with the Adam optimizer and binary cross-entropy loss, then trained for 25 epochs.

**Single prediction**: it loads one photo, scales it the same way as the training images, and prints `cat` or `dog`.

## Results

| | Accuracy after 25 epochs |
|---|---|
| Training set | 86.9% |
| Test set | **78.7%** |

The sample dog photo is correctly classified as a **dog**. The gap between training and test accuracy shows some overfitting. More epochs, dropout or larger images would likely help.

## Fixes from the original notebook

- Data paths corrected: `'data/training_set '` (with a trailing space) became `'dataset/training_set'`, and `'dataset/test'` became `'dataset/test_set'`.
- A missing comma after the test path was added.
- `Conv2D(filter=..., input-shape=...)` became `Conv2D(filters=..., input_shape=...)`, and the extra `input_shape` was removed from the second convolution layer.
- The single-prediction cell now uses `tf.keras.utils.load_img`, rescales the image like the training data, and checks `result > 0.5`.

## Run it

Use Colab with a GPU runtime (Runtime → Change runtime type) for faster training. Locally:

```bash
pip install -r ../../requirements.txt tensorflow
jupyter notebook
```

Training takes about 6 minutes on a 4-core CPU.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The images come from the course.
