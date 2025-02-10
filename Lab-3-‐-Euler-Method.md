# Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview
In order to visualize radioactive decay, we utilized the Euler method and created code to apply it. This was applied via the following steps:
* Function to create empty time and number arrays
* Function to fill array with the Euler method calculation
* Running the functions 
* Plotting the values

## Function to create empty time and number arrays
```python
# write function initialize here
def initialize(N0,tau,tmax,dt):
  '''
  input:
    N0 = initial number of nuclei
    tau = decay half-life of the nuclei
    tmax = how long to calculate N and time
    dt = the time step to use for advancing the system
  the function will:
    calculate nsteps (this is tmax/dt), and make sure nsteps in an integer.
    define arrays for time t and the number of surviving nuclei n_nuclei. These array should initially be set to zero, and they should have be nsteps long.
    set the first element of n_nuclei to N0
  return:
    t, n_nuclei arrays
  '''
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t,n_nuclei
```