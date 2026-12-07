---
title: "CME 296: Model Training"
date: 2026-12-07
---

## Lifecycle overview

- Pre-training: learning how to generate images
- Post-training: learning how to generate good images
- Tuning: learning to generate images for a special case
- Distillation: learning to generate images quickly

## Training loss

- Diffusion with DDPM minimises the predicted noise and the actual noise, score matching minimises the difference between predicted score and actual score, flow matching minimises the predicted velocity vector and the actual change, flow matching is most common nowadays

![Training loss comparison diagram]({{ '/assets/courses/cme-296-model-training/figure-01.png' | relative_url }})

- When t = 0.5 so when some noise in image but not fully noised, the task of predicting where to go becomes the most difficult, as following flow matching are close to the data distribution, but still need to figure out where to go in data distribution, for this reason t is often not sampled from a uniform distribution, but one that peaks around 0.5, to make the model better at predicted when the task is hard

![Timestep sampling distribution diagram]({{ '/assets/courses/cme-296-model-training/figure-02.png' | relative_url }})

- This is a modified normal distribution such that all values are between 0 and 1
- Lower resolution images also suffer from appearing more noisy, therefore timestep can be shifted with respect to resolution

![Resolution-dependent timestep shift diagram]({{ '/assets/courses/cme-296-model-training/figure-03.png' | relative_url }})

- m and n are images of different sizes, m being the larger image, in the above image t = 0 is no noise and t = 1 is noisy image
- REPA (Representation alignment) uses representations learned from big pre-trained models, it adds the normal loss trying to predict the velocity in flow matching to the difference between embeddings between this model and the pretrained model

![REPA representation alignment diagram]({{ '/assets/courses/cme-296-model-training/figure-04.png' | relative_url }})

![REPA representation alignment loss and projection head]({{ '/assets/courses/cme-296-model-training/figure-05.png' | relative_url }})

- It projects the transformer encoder output of the model we are training, and then computes the similarity with the pretrained representation
- This results with a significant speedup, and by only using the encoder output of the first few layers leads to best performance this is because later layers contains more local details than a semantic representation wheras earlier layrs provide semantic representation which is more similar to the pretrained encoders, the bigger the model the better the benefit

## Pre-training

- First requires getting correct images to train on, need to filter and data pipeline
- Curriculum learning involves teaching the model in a progressive manner with respect to difficulty, start with easy low resolution images from short prompts, and build towards using complex prompts with variable aspect ratios and high resolution

## Post-training

- Continued Training (CT) focuses on knowledge, eg training on a dataset of cars that a pre-trained model didn't have in its training data
- Supervised FineTuning (SFT) focuses on behaviour like lighting aesthetics and instruction following
- Preference tuning tries to introduce human preference in the way images are generated
- Preference tuning can be implemented with Reward Feedback Learning (ReFL) where you have a prompt and a series of generated images of that prompt, and rank those images, and give ratings to the images, this feeds into a reward which was how good the image is with respect to the prompt, these are used to train a reward model, which also uses Bradley-Terry

![Reward feedback learning diagram]({{ '/assets/courses/cme-296-model-training/figure-06.png' | relative_url }})

![Reward feedback learning results diagram]({{ '/assets/courses/cme-296-model-training/figure-07.png' | relative_url }})

- Preference tuning can also be implemented with Flow-Group Reward Policy Optimisation (Flow-GRPO), this also uses a prompt and generates a set of images, with some diversity between them, then as we already have a set of generated outputs for an input, we can run GRPO, calculating the Advantages, and then update the policy

![Flow-GRPO preference tuning diagram]({{ '/assets/courses/cme-296-model-training/figure-08.png' | relative_url }})

- Diffusion-Direct Preference optimisation (Diffusion-DPO) also implements preference tuning using DPO which aims to promote velocities going toward good images, and negatively reward velocities going towards bad images

![Diffusion-DPO preference tuning diagram]({{ '/assets/courses/cme-296-model-training/figure-09.png' | relative_url }})

- Prompt enhancement is also important as most users will not put the detail necessary to get good images so will transform a user input into a long, detailed prompt similar to those the model has been trained on

## Tuning

- Dreambooth tunes weights to an associated subject with rare token, for example using a specific reference image and training the model to associate a rare token, in example is its [V] with the reference image, however doing this may lead to the model regressing in its capabilities and may not be able to generate anything but the reference image which is not what you want, so have some reference of text to image prompts it did before introducing this

![DreamBooth prior preservation diagram]({{ '/assets/courses/cme-296-model-training/figure-10.png' | relative_url }})

- This process is called prior preservation loss for the 2nd term and prevents overfitting
- To only change a small number of weights, LoRA can be used which approximates matrix with product of tw low rank matricies
- DreamBooth has minimal impact on inference and high fideltiy images, however training is time consuming, and this doesn't scale well with many different reference images

## Distillation

- In image models, aim for the student model is to reduce the number of timesteps

![Image model distillation diagram]({{ '/assets/courses/cme-296-model-training/figure-11.png' | relative_url }})

- It is infeasible to replicate the many steps of the teacher with 1 step of the student directly
- Progressive Distillation asks the teacher model to make several small steps and the student to try and replicate the transition over these steps, commonly the teacher will do 2 steps and the student does 1, after this process occurs, the student swaps with the teacher, and this process repeates, halving each time till the student can do it in one shot

![Progressive distillation diagram]({{ '/assets/courses/cme-296-model-training/figure-12.png' | relative_url }})

- Instaflow, uses the reflow procedure to try and straighten the velocity trajectory, it starts from the pretrained model, applies reflow and distills the model into a single-step one

![InstaFlow reflow diagram]({{ '/assets/courses/cme-296-model-training/figure-13.png' | relative_url }})

![InstaFlow reflow trajectory diagram]({{ '/assets/courses/cme-296-model-training/figure-14.png' | relative_url }})

![InstaFlow distillation loss with teacher and student velocities]({{ '/assets/courses/cme-296-model-training/figure-15.png' | relative_url }})

- The teacher still has to solve the ODE, pre reflow, whilst the student does the straight line paths

![Comparison of MSE and LPIPS distance functions]({{ '/assets/courses/cme-296-model-training/figure-16.png' | relative_url }})

- There are different types of distance functions that can be used (capital D in distilation loss), mean square error is often not very good at this task which is why LPIPS is used
- Consistency Models (CM) predict a clean image from any point of the deterministic ODE path

![Consistency model ODE path diagram]({{ '/assets/courses/cme-296-model-training/figure-17.png' | relative_url }})

- This means lines cannot cross, so need to do consistency training which is done by passing x_t and a later x_t through the model and try and make them get the same value

![Consistency training diagram]({{ '/assets/courses/cme-296-model-training/figure-18.png' | relative_url }})

- Consistency distillation instead asks the teacher model to do the denoising between two timesteps and gets the student models to make predictions at these 2 timesteps and make them equal to each other

![Consistency distillation diagram]({{ '/assets/courses/cme-296-model-training/figure-19.png' | relative_url }})

- The student in this case may just try and predict 0 as this will only be wrong at the boundaries, therefore, boundary conditions and stop-gradient systems are used as not backpropogating through both students as otherwise they would get identical weights
- Distribution Matching Distillation tries to match output distribution between teacher and student

![Distribution matching distillation diagram]({{ '/assets/courses/cme-296-model-training/figure-20.png' | relative_url }})

- This gives some noise to the student and teacher model, and then run the student's output as the input to teacher and student to see how well it did

![Distribution matching teacher and student diagram]({{ '/assets/courses/cme-296-model-training/figure-21.png' | relative_url }})
