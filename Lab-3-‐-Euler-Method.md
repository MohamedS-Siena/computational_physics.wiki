# Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview
In order to visualize radioactive decay, we utilized the Euler method and created code to apply it. This was applied via the following steps:
* Function to create empty time and number arrays
* Function to fill array with the Euler method calculation
* Running the functions 
* Plotting the values

## Background
An ordinary differential equation is a differential equation dependent on a singular independent variable, like $f(x)$. A Taylor Series Expansion expands the results of a function as an infinite series which can be used to determine the first few values. The Euler Method approximates the results of a Taylor Expansion, usually the first derivative. In this lab we used the Euler method to approximate the radioactive decay of Uranium over time.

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

## Function to fill array with the Euler method calculation
```python
# write your calculate function here
def calculate(t,n_nuclei,dt,tau):
  '''
  input:
    time array, t
    array containing the number of surviving nuclei at each time step, n_nuclei
    dt
    tau
  the function will:
    loop over arrays and calculate: n_nuclei[i] and t[i]
  return:
    t, n_nuclei arrays
  '''
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t,n_nuclei
```
## Running the functions 
### Singular:
```python
############################################################
# This is your main program that will call the functions.
############################################################



# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05

# call initialize function
t, n_nuclei = initialize(N0,tau,tmax,dt)

# call your calculate function
t,n_nuclei = calculate(t,n_nuclei,dt,tau)
```
### Multiple:
```python
##########################################################
## code to get number of nuclei and time for dt = 0.05 s
##########################################################
dt=0.05
# initialize the arrays
t, n_nuclei = initialize(N0,tau,tmax,dt)
# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
t1,n_nuclei1 = calculate(t,n_nuclei,dt,tau)

##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################
dt=0.2

# initialize the arrays
t, n_nuclei = initialize(N0,tau,tmax,dt)
# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
t2,n_nuclei2 = calculate(t,n_nuclei,dt,tau)

##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################

dt=0.5
# initialize the arrays
t, n_nuclei = initialize(N0,tau,tmax,dt)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
t3,n_nuclei3 = calculate(t,n_nuclei,dt,tau)
```
## Plotting the values
### Singular:
```python
# plot the number of nuclei versus time using black squares
plt.figure()
plt.plot(t,n_nuclei,"ks")

# plot the analytic solution using a solid black line
plt.plot(t,N0*np.exp(-t/tau),"k-")

print("The data is a one-to-one match.")
```
This results in the following plot:

![image](https://github.com/user-attachments/assets/599bb53f-bb0d-4bf6-b2f5-8abbeee2a43a)

### Multiple:
```python
# code to plot the 3 different results
plt.figure()
plt.plot(t1,n_nuclei1,"o-",label="t1")
plt.plot(t2,n_nuclei2,"^-",label="t1")
plt.plot(t3,n_nuclei3,"s-",label="t3")

# code to plot the analytic solution
plt.plot(t1,N0*np.exp(-t1/tau),label="analytic")
# include a legend
plt.legend()
# label your axes
plt.xlabel("t (s)")
plt.ylabel("Number of nuclei")
# add a title
plt.title("Half-life decay")
```
This results in the following plot:

![image](https://github.com/user-attachments/assets/b3f0ff26-d63a-4c42-b4be-fc4d3eede579)

As we can see by the graph, if the number of time steps is small, accuracy of the function is impacted.