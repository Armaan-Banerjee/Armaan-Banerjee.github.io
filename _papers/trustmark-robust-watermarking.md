---
title: "TrustMark: Robust Watermarking and Watermark Removal for Arbitrary Resolution Images"
date: 2026-12-07
authors: "Tu Bui, Shruti Agarwal, John Collomosse"
paper_url: "https://openaccess.thecvf.com/content/ICCV2025/papers/Bui_TrustMark_Robust_Watermarking_and_Watermark_Removal_for_Arbitrary_Resolution_Images_ICCV_2025_paper.pdf"
---

## Abstract

- TrustMark is a watermarking method that uses a spatio-spectral loss function (combining spatial features, such as position in a grid, with spectral features, such as frequencies) and a 1×1 convolution layer.
- ReMark is a watermark removal method designed for re-watermarking.

## Introduction

- Standards such as C2PA address the question of who made an image by embedding metadata in it, but that metadata is often removed.
- TrustMark aims to embed a message directly in the image data (for example, "Author") without significantly altering the image, while allowing a model to detect and decode the watermark.
- It uses an encoder–decoder-based model.

## Methodology

- Both TrustMark and ReMark use 256×256 images as their base resolution.
- TrustMark has an embedder network E that encodes the watermark into a cover image, an extractor X that recovers the watermark, and a noise module N that simulates perturbations such as cropping and flipping.

![Figure 1: TrustMark embedder, noise module, and extractor (a), and ReMark watermark removal network (b)]({{ '/assets/papers/trustmark-robust-watermarking/figure-1.png' | relative_url }})

- The embedder takes cover image x and watermark w as input. The watermark is interpolated to match x's dimensions; the feature map is then convolved using 2×2 filters with internal feature dimension d.
- For the watermark backbone, the authors use a MUNIT-based network, removing channel normalization, doubling its depth, and halving the internal dimension relative to the base MUNIT model.
- Another module converts the MUNIT output to RGB. Multiple 1×1 convolutions are separated by SiLU activations and constrained with tanh.
- The watermark extractor X uses ResNet50 to predict the watermark.
- The noise model N follows the encoded image. It includes three transformations—flip, crop, and resize—and 15 perturbation sources, including JPEG compression, brightness and hue changes, Gaussian noise, and motion blur.
- The loss function accounts for both image quality and the ability to recover the watermark.
- Because the watermark is embedded in high-frequency parts of the image, adding noise or embedding a second watermark can remove it, but either approach risks degrading image quality.
- ReMark instead treats watermark removal as a denoising task, uses TrustMark's embedder and extractor, and has a KBNet backbone.
- To train ReMark, the authors embed n random watermarks and use three losses: a pixel loss measured by peak signal-to-noise ratio, a discriminator loss, and a watermark similarity loss.
- For resolution scaling, the input is first downsampled to 256×256; the residual between the watermarked and cover images at the embedding resolution is calculated and then rescaled. This treats the watermarking model as a black box and uses the residual to obtain the output image from the original input.
