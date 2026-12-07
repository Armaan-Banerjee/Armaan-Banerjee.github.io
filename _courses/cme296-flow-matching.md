---
title: "CME296: Flow Matching"
date: 2026-12-07
---

## Motivation

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-01.png' | relative_url }})

- You have an initial distribution and want to end up with a target distribution

- Flow matching is the way to "transport" the initial to the target

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-02.png' | relative_url }})

- We define p_0 as the initial distribution, sampled from Normal distribution with mean 0 and variance 1, p_1 = p_data

- Score matching was going from the clean data to noise, flow matching is going from noise to a target data distribution representing an image

- A trajectory is defined as x_t and is the path taken by the observation between time = 0 to time = 1

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-03.png' | relative_url }})

- A flow is defined using psi_t(x_0) and is a collection of trajectories which have different starting points

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-04.png' | relative_url }})

- Probability path, p_t(x) is the probability distribution of x_t at a time t, so represents how the probability distribution looks like now

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-05.png' | relative_url }})

- Vector field, also known as the velocity, is denoted u_t, is where the trajectory is moving at time t, and location x and gives direction and speed as a vector the particle should move

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-06.png' | relative_url }})

- The vector u_t can be part of a differential equation, dx = u_t(x)dt

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-07.png' | relative_url }})

- A trajectory starting from x_0 can be said to be unique if the velocity u_t(x) is Lipschitz continuous

- Lipschitz condition says there exists an M, such that for all x and y, the absolute value of f(x)*f(y) is less than or equal to M * the absolute value of (x-y)

- Mass conservation can be used to model the probability distribution, the change in the density at a time t of a particular location = the inflow of the density - outflow of density

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-08.png' | relative_url }})

- Can use the idea of divergence (nabla dot product vector field) for the right hand side of the equation

- The vector field considered in this case will be the probability flux (p_t * u_t) to weight the velcoity field appropriately by the probability of being at that point

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-09.png' | relative_url }})

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-10.png' | relative_url }})

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-11.png' | relative_url }})

- Can also be said that x_t is sampled from p_t

- In training we want to learn a model that estimates u_t(x) for all time t and all locations x

- In inference we want to sample from the initial distribution and solve the ODE numerically using this model

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-12.png' | relative_url }})

- Previous attempts to learn the velocity used the maximum likelihood, which transforms the continuity equation to be using the derivative of log(p_t) = - nabla dot u_t(x) and then simulate the ODE to maximise likelhood by integrating the divergence of the modeled velocity field , however this was very slow and expensive

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-13.png' | relative_url }})

## Flow Matching

- We want to estimate the velocity vector field using a parameterised model, the loss function is the expectation of the absolute diffecerence between the estimated velocity field and actual velocity field, however we do not know what the actual velocity field is

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-14.png' | relative_url }})

- We can instead try and simplify the problem, the aimed probability distribution that we are trying to target p_data, or p_1, is composed of samples from the training set, we can therefore use just a single point as the target, and try and transport the probability distribution to that singular point, it will become a dirac distribution as all probability concentrated on a single point, just like the dirac delta function from fourier transforms

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-15.png' | relative_url }})

- This proposes moving the initial normal distribution, and scaling the variance untill reaching x_1 and moving the mean along the path from p_0 to x_1. At t = 1, (1-t)^2 = 0, so variance = 0 and becomes dirac distribution

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-16.png' | relative_url }})

- This conditional vector field generates the conditional probability path shown earlier, by the continuity equation

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-17.png' | relative_url }})

- We can then repeat this process for other points in the training set, in below example there is only 2, and aggregate the p_t given by those points

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-18.png' | relative_url }})

- This can be written as an integral, the probability field p_t(x) = integral of p_t(x|x_1) * p(data(x_1) dx_1, summing over the probability distributions generated by each x_1 in p_data, weighted by the probability of each x_1 occuring

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-19.png' | relative_url }})

- P_t=1 = P_data as p_1(x|x_1) is the dirac distribution as previously found

- The marginal velocity field can also be found, as the integral of the conditional velocity field times the posterior mean

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-20.png' | relative_url }})

- This marginal vector field also generates the marginal probability path

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-21.png' | relative_url }})

- ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-22.png' | relative_url }})

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-23.png' | relative_url }})

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-24.png' | relative_url }})

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-25.png' | relative_url }})

- Can define a conditional flow matching loss using conditional vector field

- The second term is x_1 - x_0, as we try and model a target trajectory as (1-t)x_0 + t(x_1), so x_t is just along a straight line between the original point x_0 and target point x_1, differentiating the target trajectory with respect to time gives dx_t/dt = -x_0 + x_1, so u_t = x_1 - x_0

## Training and inference

- Training: sample from gaussian to get x_0, and clean image x_1 from p_data and sample timestep between 0 and , generate noised image, use x_t and t to predict x_1 - x_0 to calculate the loss

- Inference: sample x_0 from guassian then use eualer's method to numerically solve the ODE

  ![Flow matching course diagram or equation]({{ '/assets/courses/cme296-flow-matching/figure-26.png' | relative_url }})

