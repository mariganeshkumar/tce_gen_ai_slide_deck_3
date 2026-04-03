# Summary of Generative Adversarial Networks: Theory and Applications

This document provides a summary of the slide deck content for the "Generative Adversarial Networks: Theory and Applications" course.

## 1. Introduction to GANs
- **Concept**: GANs are generative models consisting of two networks, a **Generator (G)** and a **Discriminator (D)**, competing in a zero-sum game.
- **Analogy**: The Generator acts as a counterfeiter trying to produce fake currency, while the Discriminator acts as a police officer trying to detect fakes.
- **Comparison with VAEs**:
  - **VAEs**: Explicit density modeling, stable training, smooth latent space, but outcomes can be blurry.
  - **GANs**: Implicit density modeling, unstable training, sharp and realistic outputs, no direct encoding to latent space.

## 2. Generator and Discriminator Architectures
- **Generator**: Transforms random noise $z$ into synthetic data. Architecture depends on data modality:
  - **Images**: Spatial upsampling using Transposed Convolutions or Pixel Shuffle.
  - **Sequences**: Temporal processing using RNNs or Transformers.
- **Discriminator**: A classification network that distinguishes real data from generated data, outputting a probability $D(x) \in [0,1]$.

## 3. Loss Functions and Training
- **Minimax Game**: The training objective is formulated as:
  $$\min_G \max_D V(D,G) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_z(z)}[\log(1 - D(G(z)))]$$
- **Non-Saturating Loss**: To avoid vanishing gradients early in training for the generator, the objective $\max_G \mathbb{E}_{z \sim p_z(z)}[\log D(G(z))]$ is often used in practice.
- **Nash Equilibrium**: The goal is to reach a state where the Generator perfectly replicates the data distribution ($p_g = p_{\text{data}}$) and the Discriminator outputs 0.5 for all samples.
- **Challenges**: Training is notoriously difficult due to non-convergence, oscillations, and mode collapse.

## 4. Types of GANs
- **DCGAN (Deep Convolutional GAN)**: Uses CNNs with strided convolutions and transposed convolutions for better image quality and stability.
- **CGAN (Conditional GAN)**: Passes a condition $y$ (like a label) to both G and D to control the generation process.
- **Pix2Pix**: A conditional GAN for supervised image-to-image translation using a U-Net generator and a PatchGAN discriminator.
- **VAE-GAN**: A hybrid model that combines VAE stability with GAN output quality.
- **CycleGAN**: Translates images between domains without paired training examples, utilizing a cycle consistency loss.
