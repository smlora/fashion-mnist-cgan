# Fashion MNIST Image Generation with Conditional GAN

This project implements a **Conditional Generative Adversarial Network (CGAN)** using Keras to generate fake images of specific clothing types from the Fashion MNIST dataset. The model is trained to produce realistic-looking images for the classes **Trouser**, **Pullover**, and **Sneaker**.

## Objective

Train a CGAN model capable of generating images conditioned on specific class labels:
- Class 0 → Trouser (original label 1)
- Class 1 → Pullover (original label 2)
- Class 2 → Sneaker (original label 7)

## Dataset

- **Source**: [Fashion MNIST](https://keras.io/api/datasets/fashion_mnist/)
- **Size**: 70,000 grayscale 28x28 images
- **Filtered for this project**: Only classes 1, 2, and 7 (remapped to 0, 1, 2)

## Model Overview

### Generator:
- Takes a random noise vector and class label as input
- Outputs a 28x28 grayscale image
- Architecture includes Dense layers with LeakyReLU activations and Batch Normalization

### Discriminator:
- Receives an image and its corresponding label
- Outputs a real/fake probability
- Architecture includes convolutional layers with LeakyReLU and Dropout

### Training Strategy:
- Uses alternating training of generator and discriminator
- Optimizer: Adam (learning rate tuned)
- Loss: Binary cross-entropy for real vs. generated images
- Epochs: 3000+ iterations (custom batch-size, sample intervals, and image saving)

## Results

- Successfully generated realistic images for trousers, pullovers, and sneakers
- Generator learned to associate noise + label combinations with correct visual patterns
- Plots and image grids show clear progression over time

## Project Structure

```
fashion-mnist-cgan/
├── notebooks/
│   └── Steven_Lora_MSIT675_Project2.ipynb
├── README.md
└── requirements.txt
```

## How to Run

> This project was implemented in a Jupyter Notebook environment.

1. Clone the repo and navigate to the notebook directory:
   ```
   git clone https://github.com/smlora/fashion-mnist-cgan.git
   cd fashion-mnist-cgan/notebooks
   ```

2. Install dependencies:
   ```
   pip install -r ../requirements.txt
   ```

3. Open the notebook:
   ```
   jupyter notebook Steven_Lora_MSIT675_Project2.ipynb
   ```

4. Run all cells to train the model and view generated outputs

## Requirements

Install Python dependencies with:

```
pip install -r requirements.txt
```

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Contact

Created by [Steven Lora](https://github.com/smlora)  
Feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/smlora/) or reach out for collaboration or questions!
