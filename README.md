# Deep Learning Activities

Five notebooks covering deep learning theory and implementation — from linear regression and backpropagation fundamentals through CNNs, object detection, energy-based models, and generative models.

---

| Folder | Topic | Description |
|--------|-------|-------------|
| [activity_1](./activity_1/) | Regression, Logistic Classification & Sampling | Linear regression on the Concrete dataset, multinomial logistic regression using a pre-trained CNN feature extractor on MNIST, and sampling from custom distributions via the Box-Muller transform |
| [activity_2](./activity_2/) | Backpropagation & Model Training | Hand-derived backpropagation on a residual MLP, bias-variance tradeoff analysis, and a PyTorch model training warm-up |
| [activity_3](./activity_3/) | CNNs & Object Detection | CNN feature map visualization and translation invariance analysis (Part 1), overfitting/underfitting with CNNs on FashionMNIST (Part 2), and a Faster R-CNN pipeline from scratch — anchor generation, Region Proposal Network, ROI pooling, and detection head on the PennFudanPed pedestrian dataset (Part 3) |
| [activity_4](./activity_4/) | Representation Learning & Score-Based Models | Feature extraction and contrastive representation learning, energy-based models, and score-based generative models with Langevin dynamics sampling |
| [activity_5](./activity_5/) | Generative Models | Deep Convolutional GAN (DCGAN) with latent space interpolation and latent dimension analysis, Gaussian-Bernoulli Restricted Boltzmann Machines on KMNIST, and Variational Autoencoders |

---

## Tech Stack

Python · PyTorch · NumPy · Matplotlib · Jupyter

---

## Note on Data

The `data/` folders (MNIST, FashionMNIST, KMNIST, PennFudanPed) are excluded from this repo as they are downloaded automatically by PyTorch/torchvision at runtime.
