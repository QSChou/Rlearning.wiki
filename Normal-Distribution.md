

#### Density function

From the wiki
![Normal Distribution Density Function] (https://upload.wikimedia.org/math/a/0/1/a010fd38d85629522b165ebab39e5c15.png)

Here, \mu is the mean or expectation of the distribution (and also its median and mode). The parameter \sigma is its standard deviation with its variance then \sigma^2. A random variable with a Gaussian distribution is said to be normally distributed and is called a normal deviate.
If \mu = 0 and \sigma = 1, the distribution is called the standard normal distribution or the unit normal distribution denoted by N(0,1) and a random variable with that distribution is a standard normal deviate.

Write a function to calculate the density.
`dnf <- function(x,mu,sigma) {  `  
`  # Part 1  `  
`  p1 <- 1/(sigma*sqrt(2*pi))`  
`  # Part 2`  
`  p2 <- (x-mu)^2/2*sigma^2`  
`  # density`  
`  d <- p1*exp(-p2)`  
`  return(d)`  
`  }`  

`dnf(1.96,0,1)`
[1] 0.05844094  
The result is the same with   
`dnorm(1.96, mean=0, sd=1)`  

Case when mu = 0 & sigma = 1, use curve to plot the normal distribution;

