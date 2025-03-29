# Goal
We want to approximate the value of an integral of a function. To do so, we utilize the trapezoid integration method. The integral can also be calculated using the Monte Carlo method, and it provides a more visual depiction as well. 

# Overview
The trapezoidal integration method involves summing the trapezoidal area under a function for each $\Delta x$ between the range: $x_i$ to $x_f$. Each area is calculated via the following formula:

$$A = \frac{f(x_i)+f(x_i+\Delta x)}{2}\Delta x$$

We can create a function that utilizes this method, and we use it to calculate the area of a half-circle and the integral of the Gaussian distribution (Normal distribution). Later, we apply the Monte Carlo method to our half-circle example as an alternate way to determine its area. The Monte Carlo method involves generating random values for $x$ and $y$; those can then be plotted, and we can estimate the area based on the number of points that fall within the shape. This is given by:

$$\frac{N_{within}}{N_{total}}A_{total}$$

$A_{total}$ in this case refers to the total area of the plot.