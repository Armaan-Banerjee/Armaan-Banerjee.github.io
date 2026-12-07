---
title: "CME296: Score Matching"
date: 2026-12-07
---

Also used: [https://www.youtube.com/watch?v=B4oHJpEJBAA](https://www.youtube.com/watch?v=B4oHJpEJBAA)

## Motivation:

- Using the gradient of a fucntion can help go towards regions of higher density from a point in space x, in diffusion networks this density may represent underlying images

![Score-matching course figure 1]({{ '/assets/courses/cme296-score-matching/figure-01.png' | relative_url }})

- Find the derivative is however intractable, partially because p_data(x) relises on a probability distribution formula, which will be normalised and so relies on summing across all values in your vector space when the vector space is multi-dimensional, leading to too much compute, therefore p_data(x) is intractable and so therefore is derivative. There may also be numerical instability in low-density regions

![Score-matching course figure 2]({{ '/assets/courses/cme296-score-matching/figure-02.png' | relative_url }})

![Score-matching course figure 3]({{ '/assets/courses/cme296-score-matching/figure-03.png' | relative_url }})

- The pdf of x can be approximated by p_theta(x) which can be broken into the negative exponent which makes everything non negative, and the Z function for normalisation, this Z is what makes it intractable as we have to integrate over the whole space to make sure the probability density does not exceed 1, which becomes prolematic in high dimensions

- Should consider the derivative of log(p_data(x)) instead as it is no longer intractable due to division property of logs = difference of 2 logs

![Score-matching course figure 4]({{ '/assets/courses/cme296-score-matching/figure-04.png' | relative_url }})

- The gradient of log(Z) with respect to x is 0

- The derivative of log(p) also points in same direction of p as derivative of log(p) = derivative of p / p

![Score-matching course figure 5]({{ '/assets/courses/cme296-score-matching/figure-05.png' | relative_url }})

- It is also more numerically stable, as dividing a small number by a small number

![Score-matching course figure 6]({{ '/assets/courses/cme296-score-matching/figure-06.png' | relative_url }})

- Therefore we use it as the score function, and the aim is to follow this score

![Score-matching course figure 7]({{ '/assets/courses/cme296-score-matching/figure-07.png' | relative_url }})

- Because always following the score will end up in the same place given a starting point, we have to introduce sampling like langevin sampling which has a stochastic term , e_t allowing to explore the region

## Score estimation:

- Score matching aims to estimate the score s, parameterised by theta of x

![Score-matching course figure 8]({{ '/assets/courses/cme296-score-matching/figure-08.png' | relative_url }})

- Implicit score matching tries to do this by integrating by parts, sliced score matching projects onto vectors

![Score-matching course figure 9]({{ '/assets/courses/cme296-score-matching/figure-09.png' | relative_url }})

![Score-matching course figure 10]({{ '/assets/courses/cme296-score-matching/figure-10.png' | relative_url }})

- In the last term, nabla_x log p(x) can be rewritten using the log derivative rule as nabla_x p(x)/p(x), which cancels with the p(x) in the function, this then becomes part of an integration by parts problem (nable_x p(x) * s(x) is an integration by parts problem v<em>du), using the fact that probability densities tend to go to 0, the first part of the integral by parts solution p(x)*s_theta(x) evaluated at infinity and - inifity tend to 0. </em>

![Score-matching course figure 11]({{ '/assets/courses/cme296-score-matching/figure-11.png' | relative_url }})

![Score-matching course figure 12]({{ '/assets/courses/cme296-score-matching/figure-12.png' | relative_url }})

- THe first term, in the original equation, p(x) nabla_x log(p(x)^2) dx does not change with respect to the score function s_theta so during optimisation is just a constant and can be ignored, the end result gives implicit score matching

- In denoising score matching process:

![Score-matching course figure 13]({{ '/assets/courses/cme296-score-matching/figure-13.png' | relative_url }})

![Score-matching course figure 14]({{ '/assets/courses/cme296-score-matching/figure-14.png' | relative_url }})

- This formula makes sense as it uses the distance from point x to the mean where the data is centered, scaled by 1/sigma^2, and the minus points towards the mean, so points towards mu

- p_sigma of x can be written using the normal distribution form, taking the logarithm and then derivative with respect to x tilda

![Score-matching course figure 15]({{ '/assets/courses/cme296-score-matching/figure-15.png' | relative_url }})

- The first term is 0 as no x term, and the log of the exponential can also be rewritten using normal log rules, giving nabla_x(-1/2 (x tilda - x)^2), which can be easily differentiated to -(x tilda -x) / sigma ^2

![Score-matching course figure 16]({{ '/assets/courses/cme296-score-matching/figure-16.png' | relative_url }})

- This is the (x - mu)/sigma^2 form of the score

- Use an x from the training set, and add some gaussian noise scaled by sigma, the noised dataset can be written as q_sigma, this is done so that the model can learn from all areas in the space, rather than just those in the training set

![Score-matching course figure 17]({{ '/assets/courses/cme296-score-matching/figure-17.png' | relative_url }})

- This result is tractable

- Therefore, we add noise to p_data distribution by for each point in the training set, multiplying it by the function q

![Score-matching course figure 18]({{ '/assets/courses/cme296-score-matching/figure-18.png' | relative_url }})

- The 4 circles above represent noised versions of the points in the training set

![Score-matching course figure 19]({{ '/assets/courses/cme296-score-matching/figure-19.png' | relative_url }})

- As sigma increases, it spread the data out more

- Redefine the score matching in terms of x tilda so it becomes the expectation of the squard distance between the prediction score of x tilda and true score of x tilda

![Score-matching course figure 20]({{ '/assets/courses/cme296-score-matching/figure-20.png' | relative_url }})

- However with this approach, we will get poor estimations in low density regions when q sigma is close to p_data

![Score-matching course figure 21]({{ '/assets/courses/cme296-score-matching/figure-21.png' | relative_url }})

![Score-matching course figure 22]({{ '/assets/courses/cme296-score-matching/figure-22.png' | relative_url }})

- Both derivations make use of the original score function with the noised distribution p/q_sigma, and expand teh quadratic, the bottom explanation uses the log rule on nabla_x log(p_sigma(x)) to cancle the p_sigma(x) term, then uses marginialisation

- Leibniz integration rule is used to bring the derivative operator outside of the marginalisation to the inside ( nabla_x times p_sigma(x)). This then produces a term inside the integral of nabla_x p_sigma(x tilda | x) which can be rewritten using the log rule

![Score-matching course figure 23]({{ '/assets/courses/cme296-score-matching/figure-23.png' | relative_url }})

![Score-matching course figure 24]({{ '/assets/courses/cme296-score-matching/figure-24.png' | relative_url }})

- This is the form that CME296 (chalk board) explains as having the squared terms irrelevant as don't include score model so just become constant in the objective

- If x tilda is not likely to appear, like in low density regions, then the overall loss will be insignificant regardless if the score predicted is close to the actual score, as it is scaled by the q function of this low density point (if q sigma is close to p_data it means q_sigma of x tilda has a very small value), therefore the model will not learn the loss for this point as it will be too small

- This can be fixed by increasing the noise, increasing sigma well above 1, q_sigma is therefore very different from p_data so better estimations in low density regions

- Try estimating the score at different noise levels and sum the loss for all of them, this way as a point gets closer to higher density regions it relies on less noisy distribution, this is called NCSN

![Score-matching course figure 25]({{ '/assets/courses/cme296-score-matching/figure-25.png' | relative_url }})

![Score-matching course figure 26]({{ '/assets/courses/cme296-score-matching/figure-26.png' | relative_url }})

![Score-matching course figure 27]({{ '/assets/courses/cme296-score-matching/figure-27.png' | relative_url }})

![Score-matching course figure 28]({{ '/assets/courses/cme296-score-matching/figure-28.png' | relative_url }})

- These show using less noise distributions as getting closer to higher density regions

- ALD = Annealed Langevin Dynamics describes the process of repeatedly decreasing noise

![Score-matching course figure 29]({{ '/assets/courses/cme296-score-matching/figure-29.png' | relative_url }})

![Score-matching course figure 30]({{ '/assets/courses/cme296-score-matching/figure-30.png' | relative_url }})

- The left hand side describes the score from noisy to clean, the right hand side describes the noise to remove from noisy sample

![Score-matching course figure 31]({{ '/assets/courses/cme296-score-matching/figure-31.png' | relative_url }})

- Using the derivative of log q = - (x - mu)/sigma^2, and x being described as variance 1 - alpha bar t, and mean, mu sqrt(alpha bar t x_0), x_t is sqrt(alpha bar t x_0) - sqrt(1-alpha bar t)epsilon so minusing them = sqrt(1 - alpha bar t) epsilon

## Differential formulation:

- Instead of repeating till an abitrary value for T, do continuous evolutions instead

- Continous equivalent of adding increments of Guassian noise can use the Wiener process

![Score-matching course figure 32]({{ '/assets/courses/cme296-score-matching/figure-32.png' | relative_url }})

- Has quadratic variance, difference between points in time is a normal distribution with variance of the difference between those points

![Score-matching course figure 33]({{ '/assets/courses/cme296-score-matching/figure-33.png' | relative_url }})

![Score-matching course figure 34]({{ '/assets/courses/cme296-score-matching/figure-34.png' | relative_url }})

![Score-matching course figure 35]({{ '/assets/courses/cme296-score-matching/figure-35.png' | relative_url }})

![Score-matching course figure 36]({{ '/assets/courses/cme296-score-matching/figure-36.png' | relative_url }})

## Training:

- The forward process that was described as an SDE (stochastic differential equation) can also be reversed through a reverse SDE

![Score-matching course figure 37]({{ '/assets/courses/cme296-score-matching/figure-37.png' | relative_url }})

- In the reverse process, need to add a correction to the drift, which is where the g(t)^2... term comes from as in the forward pass, the drift deviated from where the actual data point was and took the point away from higher density regions so want to go back towards regions of higher density, using the score

- f(x) and g(t) are the same coefficients as in the forward process

![Score-matching course figure 38]({{ '/assets/courses/cme296-score-matching/figure-38.png' | relative_url }})

## Inference:

- Sample noise, then use euler-maruyama to iterate through reverse SDE, eulaer-maruyama can numerically solve the process

![Score-matching course figure 39]({{ '/assets/courses/cme296-score-matching/figure-39.png' | relative_url }})

- Repeat till find x_0, final image

## Probability flows:

- The g(t) dW term (the stochastic term) means that solving it will be slow as need 1000-2000 steps as don't know which regions will be easier or harder to find. It also introduces more soruces of error from the discretisation error of finite step sizes and introducing stochastic noise

- Optimal would be to rewrite the SDE as an ODE (ordinary differential equation) as would be much faster and less sources of error

- Fokker-planck equation can be applied to the forward SDE which describes how the probability density function of the SDE changes

![Score-matching course figure 40]({{ '/assets/courses/cme296-score-matching/figure-40.png' | relative_url }})

![Score-matching course figure 41]({{ '/assets/courses/cme296-score-matching/figure-41.png' | relative_url }})

- PF-ODE is defined as Probability Flow-Ordinary Differential Equation

- NFE stands for Number of Function evaluations

![Score-matching course figure 42]({{ '/assets/courses/cme296-score-matching/figure-42.png' | relative_url }})

- Runge-Kutta 4 uses 4 NFE and has a smaller errro
