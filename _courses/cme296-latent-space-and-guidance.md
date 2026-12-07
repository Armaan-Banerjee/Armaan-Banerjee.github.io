---
title: "CME296: Latent space and guidance"
date: 2026-12-07
---

## From pixel to latent space:

- Naive approach would to represent everything as pixel, having 3 data points per image representing the RGB intensities, and matrix of pixels with width W and height H, this can be represented with a vector with dimension n  = H x W x 3, and the space x used for diffusion is represented by these vectors

- This is a very high dimensional vector, and contains redundant info as neighbouring pixels often share similar values, and is not meaningful as a move in space results in a very noisy image

![Figure 01 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-01.png' | relative_url }})

- Semantic similarity is introduced as the idea that if 2 images are semantically similar, they broadly represent the same thing and is the broader and structural idea of an image

- Perceptual similarity focuses on local details between 2 images and so that if 2 images are perceptually similar, they look basically the same

- One approach is to use an autoencoder to transform from pixel space to latent space, the latent space is of fewer dimension than pixel space

![Figure 02 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-02.png' | relative_url }})

- Spatial compression ratio, f = H/h = W/w and is usually around 8

- The loss function for the autoencoder would be the difference between the input x, and running it through encoder and then decoder, to get x hat, the difference is squared to keep positive

- However, whilst this does have a compact representation, there is still no meaningful representation as haven't constricted the latent space, this could be solved with a constrained autoencoder

![Figure 03 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-03.png' | relative_url }})

- Instead of using the encoder directly to go to latent space, the encoder tries to predict the mean and standard deviation of the distribution, mapping x to a probability distribution, the latent representation is drawn from this distribution

- They want to structure the latent space q_phi(z|x) to approximate a normal distribution with mean 0 and standard deviation Identity

- The decoder will do a similar thing, predicting a mean (standard deviation will be fixed to a constant sigma * identity matrix) from which to sample x, from this probability distribution

![Figure 04 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-04.png' | relative_url }})

- For loss function want to maximise p_theta(x)

- Can say that this is equal to the integral of the joint probability = p_theta(x,z) dz = p(z)p(x|z), so drawing from latent space, and then getting x given we have drawn from z. p(z) is just a guassian, and p_theta(x|z) is the model, however z being high dimensional makes this intractable as have to calculate over all probabilities

- Multiply and divide by q_phi(z|x), this allows it to be rewritten as an expectation, sampling from q_phi(z|x), and allows to use Jensen's inequality again (same as from ELBO in lecture 1)

![Figure 05 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-05.png' | relative_url }})

![Figure 06 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-06.png' | relative_url }})

- This Expectation of the log can be split using the properties of logarithms, and the minus, flips the fraction for the second term

![Figure 07 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-07.png' | relative_url }})

![Figure 08 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-08.png' | relative_url }})

- However, this approach introduces a problem which is that when we get the reconstructed input( run it through the encoder and then decoder), the image appears much more blurry than the original

- The recreation loss can be rewritten as the squared pixel-wise difference between the input and reconstructed input, therefore the model will get penalised heavily even if it is off by a few pixels, and will therefore learn to average across to prevent the larger losses, causing this blur

- This is combatted with perceptual loss, which can be done by comparing the feature maps of reconstructed image and the image, the feature maps run convolutions on the input x and can detect things like edges

![Figure 09 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-09.png' | relative_url }})

- Learned perceptual image patch similarity uses exactly this difference in feature maps as part of its loss function

![Figure 10 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-10.png' | relative_url }})

- However if this loss is weighted too high, it can produce checkerboard artifacst, creating repeating squares around the image

![Figure 11 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-11.png' | relative_url }})

- Adversarial loss can also be used, which is a model where the reconstructed input is fed as input from something called a discriminator and the model determines if it is real or fake, blurry images would be marked as fake and would penalise the decoder

![Figure 12 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-12.png' | relative_url }})

![Figure 13 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-13.png' | relative_url }})

- In total we end up with 4 loss functions for the variational autoencoder, each having its own weighting

## Latent diffusion models:

- For training first train the VAE, and then train the image generation model in the VAE latent space, using a frozen VAE encoder

![Figure 14 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-14.png' | relative_url }})

- Example above uses flow matching to go towards Z_1

- For inference, start from the noisy latent space and perform diffusion / score matching / flow matching in the latent space, and then use VAE encoder to convert to pixel space

![Figure 15 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-15.png' | relative_url }})

- Above example goes from noise start at Z_0 to Z_1, uses decoder to transform to pixel space

- Decoder is normally twice as big as encoder

## Text representation:

- Transformer explanatin (see CME295)

## Image representation:

- Tokens could also be used to represent parts of images, which is what ViT (Visiion Transformer) introduces this, where embeddings learn patches of images

![Figure 16 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-16.png' | relative_url }})

- Each patch of text is passed through a linear layer which maps it to an embedding, these are then fed into the encoder and then do whatever task os required, ViT used classification

- This problem requires labels for all the classifications they want, and fits to narrow category level representation that is specified in advance, a potential imporvement is self-Distillation with no lablels (DINO)

## Contrastive learning:

- Want to group similar items together and push away dissimilar items

- Will start with the same first steps as ViT, embedding and passing it through an encoder, once fully through the encoder, project the latest embedding into a space which is shared with the text space. Text tokens are passed through a decoder only architecture before being projected to the space

- Define similarity s as the dot product of the image embedding in the space with the text embedding in the space divided by the product of their magnitudes

![Figure 17 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-17.png' | relative_url }})

- To find probability of image matching through text or text matching image, run through softmax function, water polo ball is their example of completely unrelated embedding in space

- This is how CLIP (Contrastive Language-Image Pretraining) works

![Figure 18 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-18.png' | relative_url }})

- They give every image a caption so there should be a text that matches it

- There are some challenges include large similarity matrix required per batch, global normalisation required and memory intensive, improvements include Sigmoid Loss for Language Image Pre-Training (SigLIP)

## Guidance:

- Want to add some guidance to the image generation process, trying to find the less noisy x_t given x_t+1

![Figure 19 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-19.png' | relative_url }})

- One idea is to use a classifier's knowledge to feed image generation with information on the target class

- This can use Bayes' conditional rule on P(A|B, C)

![Figure 20 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-20.png' | relative_url }})

- P_theta is the image model, phi is the classifier

- We know p_theta(x_t|x_t+1) from DDPM as a normal distribution wiht a learned mean and variance from a noise schedule

![Figure 21 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-21.png' | relative_url }})

![Figure 22 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-22.png' | relative_url }})

- Expanding the probability distribution of the classifier

![Figure 23 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-23.png' | relative_url }})

- Combining both of these gets an approximate for x_t

![Figure 24 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-24.png' | relative_url }})

- Often times studies have found the model doesn't give enough importance to the y factor, therefore a scaling term is applied, (to the shifted mean of the sigma^2 term), with something known as the w factor where w > 1

- This process involves doing the backward pass of the classifier as well, and introduces appoximations, it also requires the classifier to be trained on labeled data, and operate on noised input, and distribution of data between the models is aligned

- The classifier part can be removed using an implicit classifier, which find the probability per generation

![Figure 25 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-25.png' | relative_url }})

![Figure 26 from the course notes]({{ '/assets/courses/cme296-latent-space-and-guidance/figure-26.png' | relative_url }})
