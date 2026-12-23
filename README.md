# cgan-mnist-handwritten-digit-generation

A conditional GAN (cGAN) trained on MNIST that generates a handwritten digit (0-9) chosen by the user.

## Features
 
- Digit generation conditioned on the requested label
- One-sided label smoothing in the discriminator
- Evaluation with Fréchet Inception Distance (FID)
- Comparison of label embedding sizes (10 and 50)

## How to run
 
1. Open the Colab notebook. https://colab.research.google.com/drive/19_yLEiNT-6mEV8prS_MquGZ7yAWEwbDC?usp=sharing
2. Select **Runtime > Change runtime type > GPU**.
3. Run the first cell to install the libraries:
   ```
   !pip install -q "torchmetrics[image]" torch-fidelity
   ```
4. Run the other cells in order.
 
The full experiment trains 12 models (4 settings x 3 seeds) and takes about 2.5 hours on a free Colab GPU.
 
Outputs are saved in the `results` folder: digit grids, loss curves, trained generators and FID values (`fids.json`).

## Demo
 
The last cell asks for a digit and shows five generated versions of it.
The demo uses the generator with the best result (lowest FID) from my experiments, which is saved by running the training cell above.
In a new run, another model may score best; the file name in the demo cell can be changed to use it.
