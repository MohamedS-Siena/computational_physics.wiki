# Goal
The goal of this lab is to use the **Euler method** to model system that are changing with time.  If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using  tiny intervals of time.  This is the basic idea behind the Euler method. We apply this method to two-dimensional motion.

# Overview
In order to visualize the motion of a cannonball projectile with effects of air resistance, we utilize the Euler method to obtain position and velocity in coordinate directions. The steps necessary to do this has been compartmentalized as shown below:
* Initial Values
* Acceleration in $x$ and $y$
* Calculating position and velocity
* Plotting the results

## Setting initial values
To begin our problem, we set initial values for the variables we need in our calculation. This includes initial position and velocity as well as various constants.
```python
# enter the mass, radius of cannon ball
m = 20 # what is a good value for the mass of a cannon ball
r = 0.3 #radius of cannon ball

# enter acceleration
g = -9.81

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.01
```
For air resistance, $B_2$ is given by:

$$B_2 = \frac{1}{2}C\rho A$$

where $C$ is a constant, $\rho$ is the density of air, and $A$ is cross-sectional area.
```python
 # calculate B2 here and save it as myB2
C = 0.5
rho = 1.225
A = np.pi*r**2
myB2 = 0.5*C*rho*A
```

## Calculating acceleration
In order to calculate acceleration in $x$ and $y$, we define two functions to do so. $a_{drag}$ is given by:

$$a_{drag,x,y} = -\frac{B_2}{m}v v_{x,y}$$

$a_{drag,y}$ also includes gravitational acceleration: $g$.
```python
# write your function to calculate the horizontal acceleration
def accel_x(v,vx,m,myB2):
  '''calculates acceleration in the x direction'''
  ax = -myB2/m*v*vx
  return ax
```
```python
# write your function to calculate the vertical acceleration
def accel_y(v,vy,m,myB2):
  '''calculates acceleration in the y direction'''
  ay = g-myB2/m*v*vy
  return ay
```