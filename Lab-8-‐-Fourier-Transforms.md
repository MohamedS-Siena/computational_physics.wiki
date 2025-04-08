# Goal
The basic idea of the Fourier transform is that almost all functions can be written as the sum of cosine and sine functions. The goal of today's lab is to develop some intuition for Fourier transforms.

# Overview
The Fourier transform involves taking an input wave function to generate peaks that'll indicate the separate waves that makes up that wave function. This has useful applications in sound engineering and earthquake analysis where specific frequencies are studied. In this lab we use the Fourier transform to analyze given functions, sound files, and earthquake files. Lab procedure as follows:
* Cosine function
* Fourier and Inverse Fourier
* Sunspots
* Square wave
* Musical Instruments

Part 2:
* Creating a Fourier Transform
* Inverse Fourier
* Filtering Audio
* Read in .wav

## Cosine function
We are interested in creating a function that is the sum of three distinct cosine functions. Additionally, we generate plots to view the pattern of the three separate waves to compare to the summed wave.
```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
w = [np.pi,2*np.pi,4*np.pi]
A = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]

f1 = A[0]*np.cos(w[0]*t+phi[0])
f2 = A[1]*np.cos(w[1]*t+phi[1])
f3 = A[2]*np.cos(w[2]*t+phi[2])
```
```python
# create your graph here
plt.figure()
plt.plot(t,f1,"bo",label="f1")
plt.plot(t,f2,"ro",label="f2")
plt.plot(t,f3,"go",label="f3")
plt.xlabel("t")
plt.ylabel("f(t)")
plt.legend()

plt.figure()
plt.plot(t,f1+f2+f3,"bo")
plt.xlabel("t")
plt.ylabel("f(t)")
```
Resultant plots:

![image](https://github.com/user-attachments/assets/8d8ee118-164e-400f-a84e-cfa3179dd1d3)

![image](https://github.com/user-attachments/assets/cfdffe19-3782-4b7c-9a09-3a69887f7a09)

## Fourier and Inverse Fourier
Using the Fourier transform in the numpy module, we take the Fourier of our wave function and create a plot of the power vs frequency.
```python
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(f1+f2+f3)

# set power equal to the absolute value of Y
power = np.abs(Y)# the power

# set n equal to the length of the time array
n=len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()

plt.figure()
plt.plot(freq,power,"bo")
plt.xlabel("frequency")
plt.ylabel("power")
plt.grid()
```
Resultant plot:

![image](https://github.com/user-attachments/assets/a0e2d3bc-35d1-426f-8558-54b67b86cf92)

The inverse Fourier function is also built into numpy and we input the output from the previous section and compare to our original wave function.
```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.figure()
plt.plot(t,Yinv)
# overplot sumwave vs t using a dashed line
plt.plot(t,f1+f2+f3,"--")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/fd264ad2-3f5d-4952-aaca-f92949a5f6ca)

Conclusive points:
* The significant frequencies of the Fourier correspond to the periods of the three original cosine functions.
* The amplitudes of the Fourier is 50x to the amplitudes of the three cosine waves.

## Sunspots
