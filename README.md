# GANs

# Overview

This project is based on the Kaggle “GANs Getting Started” competition, where the goal is to transform natural landscape photos into Monet-style paintings using Generative Adversarial Networks (GANs). I implemented a CycleGAN that learns unpaired image-to-image translation between two datasets: Monet paintings and real-world landscape photos.

# Dataset

Monet paintings: ~300 images

Landscape photos: ~7,000 images

Images were resized to 128×128 for training (smaller size helps avoid GPU memory issues).

Preprocessing: pixel values scaled to [-1, 1] for stable GAN training.

# Approach
## Model

## CycleGAN architecture:

2 Generators:

Photo → Monet

Monet → Photo

2 Discriminators:

Judge Monet vs generated Monet

Judge Photo vs generated Photo

## Loss functions:

Adversarial loss (encourage realistic outputs)

Cycle-consistency loss (preserve structure when translating forward and backward)

Identity loss (stabilizes training, preserves colors)

Optimizers: Adam with learning rate = 2e-4, β1=0.5

# Training

Images normalized to [-1, 1]

Batch size = 1 (to avoid out-of-memory errors)

Trained for 400 steps per run (due to Kaggle GPU time constraints)

Losses logged for Generator and Discriminator separately

# Results

Generated Monet-style images captured the artistic color palettes and brushstroke textures of Monet paintings.

Limitations: Images were somewhat blurry, with weaker edge details and occasional artifacts.

Leaderboard score (FID): 307.15 (lower is better).

# What worked well:

Cycle-consistency loss (λ=10)

Instance normalization

Identity loss λ=0.5

# What didn’t help:

Larger image sizes (256×256) → caused instability and memory errors

Too many residual blocks → slowed training without big quality gains

# Future Improvements

Train at higher resolution (256×256) with more compute.

Use pretrained perceptual losses (VGG) to preserve content better.

Experiment with StyleGAN2 or CUT for sharper results.

Increase epochs for improved stability.
