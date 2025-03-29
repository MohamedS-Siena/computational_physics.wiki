# Goal
We want to approximate the value of an integral of a function. To do so, we utilize the trapezoid integration method. The integral can also be calculated using the Monte Carlo method, and it provides a more visual depiction as well. 

# Overview
The trapezoidal integration method involves summing the trapezoidal area under a function for each $\Delta x$ between the range: $x_i$ to $x_f$. Each area is calculated via the following formula:

$$A = \frac{f(x_i)+f(x_i+\Delta x)}{2}\Delta x$$

We can create a function that utilizes this method, and we use it to calculate the area of a half-circle and the integral of the Gaussian distribution (Normal distribution). Later, we apply the Monte Carlo method to our half-circle example as an alternate way to determine its area. The Monte Carlo method involves generating random values for $x$ and $y$; those can then be plotted, and we can estimate the area based on the number of points that fall within the shape. This is given by:

$$\frac{N_{within}}{N_{total}}A_{total}$$

$A_{total}$ in this case refers to the total area of the plot.

This lab follows the following sequence:
* Function for Trapezoid Integration Method
* Area of Half-Circle
* Integral of Gaussian Distribution
* Compared to Built-In Functions
* Monte Carlo

## Function for Trapezoid Integration Method
Given arrays of x and y, we can define a function to calculate the area using the formula detailed above.
```python
def trap(x,y):
  z=0
  for i in range(1,len(x)):
    z+=(y[i-1]+y[i])/2*(x[i]-x[i-1])
  return z
```

## Area of Half-Circle
Given an array of x values, we define a function to calculate exact y values corresponding to a circle of specified radius.
```python 
def mycircle(x,r=2):
  y = np.sqrt(r**2-x**2)
  return y
```
To test our trapezoid function, we make an array for x for a number of values between -r and +r, and use the mycircle function to get an array for y.
```python
x = np.linspace(-2,2,100)
y = mycircle(x)

a = trap(x,y)
print(f"Area of half of a circle of 2 radius: {a:.5f}")
```
This returns the value: 6.27644. This can be compared to the actual value: $2\pi$, which evaluates to about 6.283: about a 0.1% error between the two. If we increase the number of steps for x, the accuracy improves.

## Gaussian Distribution
The Gaussian function is given by: 

$$f(x) = \frac{1}{\sqrt{2\pi}\sigma}e^{\frac{1}{2}(\frac{x-\bar{x}}{\sigma})^2}$$