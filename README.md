# Introduction to Deep Generative Models - Practical Exercises
[![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License](https://img.shields.io/github/license/minetriforce/Gen_AI-TDs)](./LICENSE)  

This repository contains my solutions and implementations for the practical exercises of the **Introduction to Deep Generative Models** course, originally created and taught by **Arthur Satouf** ([@arthur-75](https://github.com/arthur-75)).

## Covered topics

These hands-on labs explore the core architectures and mathematical foundations of modern Generative AI:

### 1. Autoencoders & Variational Autoencoders (`TP1`)
* **Autoencoders (AE):** Latent space compression, encoder-decoder architectures, and reconstruction loss (`TP_1_1_AE.ipynb`).
* **Variational Autoencoders (VAE):** Probabilistic latent spaces, Kullback-Leibler (KL) divergence, the reparameterization trick, and generative sampling (`TP_1_2_VAE.ipynb`).
* **Facial Image Generation:** Applying VAEs to complex datasets (CelebA) for face generation and latent space interpolation (`TP_1_3_VAE_Face.ipynb`).

### 2. Generative Adversarial Networks (`TP2`)
* **Standard GANs:** Adversarial training dynamics (Generator vs. Discriminator) applied to image generation (`TP_2_1_GAN_Lego.ipynb`).
* **Wasserstein GAN with Gradient Penalty (WGAN-GP):** Overcoming mode collapse and training instability using Lipschitz constraints (`TP_2_2_WGAN_GP.ipynb`).
* **Conditional WGAN-GP:** Controlling the generation process using class labels/attributes on the CelebA dataset (`TP_2_3_Conditional_WGAN_GP.ipynb`).

### 3. Denoising Diffusion Probabilistic Models (`TP3`)
* **DDPM Sampling:** Understanding the reverse diffusion process and iterative denoising to generate samples from pure Gaussian noise (`TP3_1_DDPM_Sampling.ipynb`).
* **DDPM Training:** Implementing the forward noise schedule and training a U-Net backbone to predict noise (`TP3_2_DDPM_Training.ipynb`).
* **Conditional Diffusion:** Guiding image synthesis with conditioning mechanisms (`TP3_3_Conditional_Diffusion.ipynb`).


## Repository Structure

```text
Gen_AI-TDs/
├── data/                           # Datasets used across the exercises
├── models/                         # Saved model checkpoints and weights
├── notebooks/
│   ├── TP1/                        # Autoencoders & VAEs
│   │   ├── TP_1_1_AE.ipynb
│   │   ├── TP_1_2_VAE.ipynb
│   │   └── TP_1_3_VAE_Face.ipynb
│   ├── TP2/                        # GANs & WGAN-GP
│   │   ├── TP_2_1_GAN_Lego.ipynb
│   │   ├── TP_2_2_WGAN_GP.ipynb
│   │   └── TP_2_3_Conditional_WGAN_GP.ipynb
│   └── TP3/                        # Diffusion Models (DDPM and DDIM)
│       ├── diffusion_utilities.py
│       ├── TP3_1_DDPM_Sampling.ipynb
│       ├── TP3_2_DDPM_Training.ipynb
│       └── TP3_3_Conditional_Diffusion.ipynb
├── src/gen_ai_tds/         
├── videos/                         # Generated animations / training progression videos
├── pyproject.toml                  # Project dependencies and configuration
└── uv.lock                         # Reproducible dependency lockfile
```

## Launch the notebooks
Each notebook can be executed either directly in the cloud via **Google Colab** or **locally** using `uv`.

### Run on Google Collab
Every notebook includes an "Open in Colab" badge at the top of the file. Simply click the badge inside any .ipynb file on GitHub to launch and run it directly in your browser with free GPU support.

### Run locally with uv
1. Clone the repository
```
git clone https://github.com/Minetriforce/Gen_AI-TDs.git
```

2. Install dependencies and sync the environment with [uv](https://docs.astral.sh/uv/) :
```
uv sync
```

3. Open with your preferred IDE or run in your termina :
```
uv run jupyter_lab
```
