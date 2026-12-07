---
title: "CME296: Diffusion models"
date: 2026-12-07
---

## Problem statement

- Given a sample of observations from dataset, generate new images from a distribution of images
- Most common strategy is to generate from noise because noise is easy to sample, introduces randomness and guassian distribution used to crate this noise has nice properties

## Forward / backward process

- DDPM was first paper to try this denoising process
- Adding noise is known as the forward process using some function q which you defined
- Learning to denoise an image is known as the reverse process using a model

  ![Diffusion models figure 01]({{ '/assets/courses/cme296-diffusion-models/figure-01.png' | relative_url }})
- Each image is composed of pixels giving it a height and width, each pixel also has rgb values

  ![Diffusion models figure 02]({{ '/assets/courses/cme296-diffusion-models/figure-02.png' | relative_url }})
- The image can therefore be thought of as a vector of pixels, with a value for each rgb value for each pixel in the image

  ![Diffusion models figure 03]({{ '/assets/courses/cme296-diffusion-models/figure-03.png' | relative_url }})
- In high dimensional space, like the vector the image represents, the normal distribution can be represented using a function of expectation and covariance matrix
- The expectation vector contains the means that will be sampled from, teh covariance matrix shows how much each relates to each other
- Normally in diffusion models it will be isotropic

  ![Diffusion models figure 04]({{ '/assets/courses/cme296-diffusion-models/figure-04.png' | relative_url }})
- The variance of the data across all directions is therefore the same

  ![Diffusion models figure 05]({{ '/assets/courses/cme296-diffusion-models/figure-05.png' | relative_url }})
- ![Diffusion models figure 06]({{ '/assets/courses/cme296-diffusion-models/figure-06.png' | relative_url }})
- Normal distribution in higher dimensions only changes the 2pi sigma part
- The noise being sampled is sampled from normal distribution, the expectation vector is normally the 0 vector, and the variance (sigma^2) = 1 normally

  ![Diffusion models figure 07]({{ '/assets/courses/cme296-diffusion-models/figure-07.png' | relative_url }})
- ![Diffusion models figure 08]({{ '/assets/courses/cme296-diffusion-models/figure-08.png' | relative_url }})
- In the forward process, all components of q are chosen as something called the "noise schedule" which refers to the coefficients being multiplied
- ![Diffusion models figure 09]({{ '/assets/courses/cme296-diffusion-models/figure-09.png' | relative_url }})
- Q is drawn from a normal distribution given the previous step x_t-1, with the expectation vector being a coefficient times x_t-1 and variance coeffiecient times the identity matrix
- This can also be written as scaling the previous image by some coefficient, and then adding a scaled sample of the noise sampled from a normal distribution
- The coefficients are written such that the variance is preserved, this is called variance preserving

  ![Diffusion models figure 10]({{ '/assets/courses/cme296-diffusion-models/figure-10.png' | relative_url }})
- The coefficients get larger each time in the process, so more noise is added at each turn
- Because of the properties of gaussians, we can go straight to q(x_t|x_0)

  ![Diffusion models figure 11]({{ '/assets/courses/cme296-diffusion-models/figure-11.png' | relative_url }})
- ![Diffusion models figure 12]({{ '/assets/courses/cme296-diffusion-models/figure-12.png' | relative_url }})
- ![Diffusion models figure 13]({{ '/assets/courses/cme296-diffusion-models/figure-13.png' | relative_url }})
- By using this iterative formula, it will allow us to get a formula for x_t given x_0
- ![Diffusion models figure 14]({{ '/assets/courses/cme296-diffusion-models/figure-14.png' | relative_url }})

## Variation formulation

- For model p in reverse pass, want to find parameters theta that maximise the probability of the model seeing your training data
- ![Diffusion models figure 15]({{ '/assets/courses/cme296-diffusion-models/figure-15.png' | relative_url }})
- Joint probability distribution of variables x_1 and x_2. P(x_1, x_2) = p(x_1) \* p(x_2|x_1)
- ![Diffusion models figure 16]({{ '/assets/courses/cme296-diffusion-models/figure-16.png' | relative_url }})
- ![Diffusion models figure 17]({{ '/assets/courses/cme296-diffusion-models/figure-17.png' | relative_url }})
- If you want to get one of those variables, sum (or integrate) across the joint probability distribution

  ![Diffusion models figure 18]({{ '/assets/courses/cme296-diffusion-models/figure-18.png' | relative_url }})
- Same thing applies for more than 2 variables

  ![Diffusion models figure 19]({{ '/assets/courses/cme296-diffusion-models/figure-19.png' | relative_url }})
- Sometimes in papers, the joint probability distribution of t, p(x_1, x_2, x_3, ..., x_T) is written as p(x_1:T)
- ![Diffusion models figure 20]({{ '/assets/courses/cme296-diffusion-models/figure-20.png' | relative_url }})
- The backward pass's definition of log(p_theta(x_0)) can be marginlaised using the joint probability theory as the log integral of p_theta(x_0, x_1:T)dx_1:T however this is not computable as the vectors are too large
- Instead the lower bound is derived for maximum log-likelihood estimation, the terms of this lower bound is expanded, the lower bound can then be shown to be tractable (can be easily dealt with), and the final loss function can be deduced
- ELBO is the evidence lower bound and is an expression of the quantity that is a lower bound than the quantity that we care about, log(p_theta(x_0))
- It relies on the fact that we want to use q which has already been defined for the forward section

  ![Diffusion models figure 21]({{ '/assets/courses/cme296-diffusion-models/figure-21.png' | relative_url }})
- ![Diffusion models figure 22]({{ '/assets/courses/cme296-diffusion-models/figure-22.png' | relative_url }})
- ![Diffusion models figure 23]({{ '/assets/courses/cme296-diffusion-models/figure-23.png' | relative_url }})
- ![Diffusion models figure 24]({{ '/assets/courses/cme296-diffusion-models/figure-24.png' | relative_url }})
- ![Diffusion models figure 25]({{ '/assets/courses/cme296-diffusion-models/figure-25.png' | relative_url }})
- KL in continuous form is the integral of the ratio of the logs times the true distribution p(x) with respect to x, or the expectation of the log of the ratio of distribution
- This is also the same form that ELBO is written in, therefore we can rewrite ELBO as the KL between the q function and p_theta

  ![Diffusion models figure 26]({{ '/assets/courses/cme296-diffusion-models/figure-26.png' | relative_url }})
- Bayes' rule defines p(A|B) = p(B|A)p(A)/p(B)

  ![Diffusion models figure 27]({{ '/assets/courses/cme296-diffusion-models/figure-27.png' | relative_url }})
- ![Diffusion models figure 28]({{ '/assets/courses/cme296-diffusion-models/figure-28.png' | relative_url }})
- ![Diffusion models figure 29]({{ '/assets/courses/cme296-diffusion-models/figure-29.png' | relative_url }})
- ![Diffusion models figure 30]({{ '/assets/courses/cme296-diffusion-models/figure-30.png' | relative_url }})
- Make the assumption that what we want to learn is a guassian
- We end up with the KL divergence of a guassian and a guassian
- Loss function ends up being the difference between the noise you want to predict and the noise you sample to go from clean image to noisy image
- ![Diffusion models figure 31]({{ '/assets/courses/cme296-diffusion-models/figure-31.png' | relative_url }})

## Training and inference

- Training:
- ![Diffusion models figure 32]({{ '/assets/courses/cme296-diffusion-models/figure-32.png' | relative_url }})
- ![Diffusion models figure 33]({{ '/assets/courses/cme296-diffusion-models/figure-33.png' | relative_url }})
- Inference:
- ![Diffusion models figure 34]({{ '/assets/courses/cme296-diffusion-models/figure-34.png' | relative_url }})

## Faster sampling with DDIM

- Try to derive a formula via induction

  ![Diffusion models figure 35]({{ '/assets/courses/cme296-diffusion-models/figure-35.png' | relative_url }})
- However still need to evaluate the function several times, the summation of e_theta(x_s, s)
- Try to skip steps:

  ![Diffusion models figure 36]({{ '/assets/courses/cme296-diffusion-models/figure-36.png' | relative_url }})
- ![Diffusion models figure 37]({{ '/assets/courses/cme296-diffusion-models/figure-37.png' | relative_url }})
- ![Diffusion models figure 38]({{ '/assets/courses/cme296-diffusion-models/figure-38.png' | relative_url }})
- Q is parameterised by sigma which becomes a hyperparamater
