---
title: "CME296: Architectures"
date: 2026-12-07
---

![Figure 01 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-01.png' | relative_url }})

![Figure 02 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-02.png' | relative_url }})

- Generation models are given 3 inputs, noisy latent image, a noise level and a condition (eg like the prompt), and normally predict the velocity in modern models but could be noise or score too

## U-net

- As humans, the eye scans over the image, taking in small sections as a time, U-net aims to mimic human vision using "inductive" bias trained in the model

- A way to mimic this eye scan is to use a convolution filter, which creates a feature map (also known as activation map), this can extract features like edges, corner, textures, patterns and shapes

- Input images have a depth (also known as channels) due to the colour (eg 3 depth for RGB), the convolution filer keeps the same depth when creating feature maps

- Receptive field, is the area that the activation map can "see", the area that it can see if a function of the filter dimension and the stride, the stride is how many pixels the convolution moves along to start the next convolution (eg in a stride of 2, it doesn't do the convolution of the neighbouring pixels but the one after)

![Figure 03 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-03.png' | relative_url }})

- Images can be downsampled, by either taking the average value of pixels in a square (average pooling) or taking the maximum. (max pooling), this is done such that smaller size convolutions have a larger receptive field as it covers more of the image

![Figure 04 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-04.png' | relative_url }})

- The transpose convolution can be used when need to upsample which uses filters to broadcast elements from the input to the output

![Figure 05 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-05.png' | relative_url }})

- This arch is called U-net, and between layers of the same size there is a connection to carry some information

- In the downsampling, there is a mix of convolution and max pooling such that the number of features is halved at each step, during this process relevant features are extracted, similar to an encoder

- In upsampling there are mixture of up-convolution and convolutions, number of features is doubled at each step, there is a 1x1 convolution at the last step before getting output, and this process is similar to a decoder

- The copy and crop connections between those of the same size (long arrows on diagram) avoids losing local information, this means that in the upsampling step, the features generated are concatenated to the original feature maps at the downsampling step

- U-net so far only takes as input the noisy latent image, we want to add the timestep and condition too, the timestep can be represented as a vector of sinusoidal quantities

![Figure 06 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-06.png' | relative_url }})

- To represent the condition (which is text), either just embed them using a predefined class (like in ViT model), or put through through an LLM to get rich embeddings, this is the most common way

- These vectors can be added by modifying the feature maps to also represent these vectors

![Figure 07 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-07.png' | relative_url }})

## Diffusion transformer

- Want a model to preserve local details across long distances (eg when trying to show a mirror, pixels in different part of image will be similar as show reflection), to do this the diffusion transformer gets rid of the inductive bias

- The diffusion transformer start the same way as ViT, running patches of an image after cutting an image up into small pieces,  through the encoder part of a transformer

![Figure 08 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-08.png' | relative_url }})

- The patchify operation in the diagram takes in the noised latent image, and divides it up into input tokens, and the embed operation does the same process as before for the timestep using sinusoidal components, and has a label based embedding for y

- To make both the image tokens and t and y embeddings work together, they first tried adaptive layer normalisation which modulated the tokens in a similar way as U-net, then they tried cross-attention between the patchified image tokens and these vectors, and then tried in-context conditioning, simply concatenating the t and y vector to the end of the noised latent image tokens. They found adaptive layer norm was the most effective then cross-attention then in-context conditioning

- In adapative layer norm, the components of the input vector, x have a semantic meaning, like the intesnity of a certain colour. At the beginning when t  is close to 0 (t ranges between 0 and 1, 0 is the noised image we are sampling from), need the global structure, at the end when t is close to 1, there is almost no noise and want to focus on local details

![Figure 09 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-09.png' | relative_url }})

- Want to modulate the vector with respect to the timestep and class label, this can be achieved through determining the intensity as a function of conditions, running t and c through a projection to get vectors alpha, gamma and beta

- The projection can be a activation or linear layer, and splits thsi combined timestep and class label vector into the 3 vectors

![Figure 10 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-10.png' | relative_url }})

- Then modulate the tokens of the input image, x, first by normalising and then multiplying by (1 + gamma) then adding beta, performing a function on this (such as running through attention on the tokens) and then multiplying by alpha

![Figure 11 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-11.png' | relative_url }})

- alpha acts as a gate, gamma acts as a scaling factor on x, and beta acts as a shift

- Commonly at the beginning alpha is set to 0, so there is no impact from the timestep or condition

- They find using smaller patch sizes and larger transformer size gets best results

## DiT end to end exampling

- Feeding prompt of "teddy bear" to image generation model, with aim to output generated image of this

- Convert into latent space learned by VAE and sample from the standard normal distribution, z_0

![Figure 12 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-12.png' | relative_url }})

- Divide this Z_0 into patches of dimension p x p x c

![Figure 13 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-13.png' | relative_url }})

- This results in I^2/p^2 patches

- For each patch, project with linear projection them to get patch embedding of a vector with dimension d, and add a positional embedding to each patch embedding to get position aware patch embedding

- Add the timestep and label embedding together to get the condition embedding, input the condition embedding to an MLP layer to get 6 vectorrs, 2 gates. scales and shifts. There are 2 of each because there are 2 operations in each transformer block, attention and feed forward network

![Figure 14 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-14.png' | relative_url }})

- For the position aware patch embeddings, normalise and then scale and shift with the first of the scale and shift vectors, then run these through self attention and then gate with the first gate vector, add this result to the residual stream

![Figure 15 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-15.png' | relative_url }})

- Repeat this process with the Feed forward network, the oepration being the FFN which afterwards gate with the second gate vector

- At end of this process have a contextualised latent state matrix, which can be use to predict velocity at time = 0 (in flow matching example)

![Figure 16 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-16.png' | relative_url }})

- This predicted velocity can be used to update z_0

![Figure 17 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-17.png' | relative_url }})

- Feed this updated z image and timestep to the diffusion transformer, class label should not have changed and keep repeating until t=1

![Figure 18 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-18.png' | relative_url }})

![Figure 19 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-19.png' | relative_url }})

- Once at final latents, pass it through the VAE decoder to get pixel space image

## Multimodel DiT

- In normal DiT, all patch embeddings are modulated by the condition embedding in the same way, however this can be problematic, eg when specifying 2 different colours in an image like white wall and brown floor, as the modulation affects the patches for the wall and floor the exact same

- Instead, we want all tokens to be modulated the same for the timestep embedding as all being generated for next iteration but allow a more complex feature for the condition (prompt)

- This can be achieved with either cross attention or joint attention, joint attention has become most popular form where self attention occurs on both path and condition embeddings

![Figure 20 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-20.png' | relative_url }})

- This becomes known as a MultiModal-Diffusion Transformer (MM-DiT) and can use single-stream where both modes share a residual stream or double-stream where each modality has its own stream or could have hybrid where there are both single-stream and double-stream layers, state of the art uses hybrid now

![Figure 21 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-21.png' | relative_url }})

![Figure 22 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-22.png' | relative_url }})

![Figure 23 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-23.png' | relative_url }})

## Optimisations

- For position embeddings, an approach is to add a sinusidal embedding of sin or cos with absolute position encodings

- RoPE rotates query and key vectors with the rotation matrix

![Figure 24 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-24.png' | relative_url }})

- However this is the 1d case in text, where it just follows in a line, images are 2d

- One idea is axial RoPE which seperates the axis and seperates the vector such that some get rotated by the x rotation matrix, others by the y rotation matrix, in the example below the even and odd components get rotated by seperate matricies

![Figure 25 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-25.png' | relative_url }})

- Another way is called 2D mixed RoPE which mixes both axes as part of the same rotation matrix

![Figure 26 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-26.png' | relative_url }})

- Other approaches make use of the fourier transform and then apply axial or mixed RoPE

- In order to tell the model where the centre is, the cooridnates are centred on the centre of the image

![Figure 27 from CME296: Architectures]({{ '/assets/courses/cme296-architectures/figure-27.png' | relative_url }})
