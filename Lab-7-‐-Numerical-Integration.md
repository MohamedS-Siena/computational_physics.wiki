# Goal
We want to approximate the value of an integral of a function. To do so, we utilize the trapezoid integration method. To visualize our integration method at work, we use Monte Carlo method to simulate values. 

# Overview
The trapezoidal integration method involves summing the trapezoidal area under a function for each $\delta x$ between the range: $x_i$ to $x_f$. Each area is calculated via the following formula:

$$A = \frac{f(x_i)+f(x_i+\delta x)}{2}\delta x$$