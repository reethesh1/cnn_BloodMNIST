# BloodMNIST Classification Using CNN

A simple PyTorch CNN that classifies small blood cell images into 8 categories.

## What it does


It takes a 28 × 28 RGB image from the BloodMNIST dataset and predicts which of the 8 blood cell types it shows.

## Dataset

- **Dataset:** BloodMNIST, from MedMNIST
- **Images:** 28 × 28, RGB
- **Classes:** 8
- **Training:** 11,959 images
- **Validation:** 1,712 images
- **Test:** 3,421 images
- **Total:** 17,092 images

The classes are unevenly sized, so some types appear much more often than others.

## Model

A small custom CNN:

1. Conv layer: 3 → 16 channels, 3 × 3 kernel, ReLU, then 2 × 2 max pooling
2. Conv layer: 16 → 32 channels, 3 × 3 kernel, ReLU, then 2 × 2 max pooling
3. Flatten to 1,568 features
4. Fully connected layer: 1,568 → 8 outputs

## Training

- **Loss:** CrossEntropyLoss
- **Optimiser:** Adam
- **Learning rate:** 0.001
- **Batch size:** 64
- **Preprocessing:** tensors, normalisation using the training-set mean and standard deviation

## Results so far

After about 6–7 epochs:

- **Training loss:** 0.2521
- **Training accuracy:** 90.79%

Validation and test results are still to be added.

## Next steps

- Check validation and test accuracy
- Add a confusion matrix and precision, recall, and F1-score
- Look at performance for each class
- Try dropout, batch normalisation, data augmentation, and class weighting

## How to run

1. Open `BloodMNIST_CNN.ipynb` in Google Colab.
2. Install the dependencies if needed.
3. Run the cells from the top: load the data, build the model, train, then evaluate.

## Project files

```text
BloodMNIST-CNN/
├── BloodMNIST_CNN.ipynb
├── README.md
└── results/
    ├── training_results.png
    ├── confusion_matrix.png
    └── predictions.png
```

## Note

This is an educational project. It is not for clinical diagnosis or medical decisions.
