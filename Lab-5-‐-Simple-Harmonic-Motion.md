# Goal
We want to visualize the motion of a spring-mass harmonic oscillator. To do so we import data of a mass-spring system and analyze it to determine necessary constants. Using those constant we apply the Euler Method to determine the position and velocity. This method gives us an incorrect approximation, so we use the Euler-Cramer method instead.

# Overview
In order to visualize the motion of a mass-spring system, we attempt to utilize the Euler Method, then use the Euler-Cramer Method to obtain position and velocity. This has been done in the order indicated below:
* Visualize Data and Plot Solution for Simple Harmonic Oscillator
* Model Motion with Euler Method
* Model Motion with the Euler-Cromer Method
* Dampening of System

## Visualize Data
We import data of a mass-spring system and use it to determine realistic constants we will use later. First we import the data:
```python
!pip install wget
import wget

!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv

# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')

# print data so you can see the column names
print(data)

# save the time and position data
t = data["Time(s)"]
x = data["Position(m)"]
v = data["Velocity(m/s)"]
# subtract the mean of the position from the position
x = x - np.mean(x)
```
Then we can plot this data:
```python
# code to plot your position vs time data here
plt.plot(t,x,"bo")
plt.xlabel("t (s)")
plt.ylabel("x (m)")
```
Resulting in:

![image](https://github.com/user-attachments/assets/c88bc083-05cb-4665-8681-d1ae3d2a3270)

We can then determine the necessary constants we will use later: A, T, and omega. Amplitude (A) is the height from the initial position (0) to the peak. The period (t) is the length of time between the peaks. And omega is calculated using: $\omega = \frac{2\pi}{T}$. We estimated these values to be: 0.04, 0.8, and 7.85 respectively. We can then use these values to calculate the position analytically using the formula:

$$x = Acos(\omega t-\phi)$$

We make a function to calculate this, then plot the output value.
```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def pos(A,omega,phi,t):
  '''
  calculates position (x)
  '''
  x = A*np.cos(omega*t-phi)
  return x
```
```python
# enter your code to plot your data and analytic solution
# be sure to use your function
phi = 0
pos = pos(A,omega,phi,t)
plt.figure()
plt.plot(t,pos,"bo",label="Analytic")
plt.plot(t,x,"ko",label="Data")
plt.xlabel("t (s)")
plt.ylabel("x (m)")
plt.legend()
```
Resulting plot:

![image](https://github.com/user-attachments/assets/79c834fa-562e-4885-9cd9-bbac5f82a29e)

As we can see, the analytic solution is more precise than the data.