# Goal
The basic idea of the Fourier transform is that almost all functions can be written as the sum of cosine and sine functions. The goal of today's lab is to develop some intuition for Fourier transforms.

# Overview
The Fourier transform involves taking an input wave function to generate peaks that'll indicate the separate waves that makes up that wave function. This has useful applications in sound engineering and earthquake analysis where specific frequencies are studied. In this lab we use the Fourier transform to analyze given functions, sound files, and earthquake files. Lab procedure as follows:
* Cosine Function
* Fourier and Inverse Fourier
* Sunspots
* Square Wave
* Musical Instruments

Part 2:
* Creating a Fourier Transform
* Inverse Fourier
* Filtering Audio
* Read in .wav

## Cosine Function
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
First we load in our necessary data:
```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt

# code to read in file
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt("sunspots.txt",unpack=True)
```
We can create a graph of the data:
```python
plt.plot(month,nspots,"b-")
plt.xlabel("month")
plt.ylabel("# of sunspots")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/7cfbcaa9-04e3-4844-b7ac-064e569b70a7)

Then we do our Fourier transform.
```python
# run np.fft.rfft on nspots
Y = np.fft.rfft(nspots)

# copy code from part 2 to convert the output of np.fft.rfft to power
# set power equal to the absolute value of Y
power = np.abs(Y)# the power

# set n equal to the length of the time array
n=len(month)

# calculate the time step between data points
dt = month[1]-month[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)

# calculate the corresponding frequencies using np.fft.rfftfreq


# calculate the period corresponding to each frequency
period = 1/freq/12

# plot the power versus period, rather than versus frequency
plt.figure()
plt.plot(period,power,"bo")
plt.xlabel("period")
plt.ylabel("power")
plt.grid()
```
Resultant plot:

![image](https://github.com/user-attachments/assets/f5a78b24-85d6-4620-895d-f0fcf307ade6)

The known value of the period for sunspots is 11 years; the Fourier peak corroborates this value.

## Square Wave
A square wave can be created from the sum of multiple sine functions.
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum=0
t = np.linspace(0,4,100)
plt.figure()
for i in range(1,100,2):
  # compute a new sine function
  f = np.sin(i*w0*t)/(a0*i)
  # plot the sine versus time
  plt.plot(t,f)
  # add the new function to the sum
  sum+=f

# plot the sumwave vs time
plt.plot(t,sum,"k-")
plt.xlabel("time")
plt.ylabel("amplitude")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/8f4aed09-dbac-42fd-a2d2-e10bfa1742a0)

## Musical Instruments
We read in audio files and generate plots for them. 
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano = np.loadtxt("piano.txt",unpack=True)
trumpet = np.loadtxt("trumpet.txt",unpack=True)
```
```python
# plot the waveforms
plt.figure()
plt.plot(piano)
plt.title("piano")
plt.figure()
plt.plot(trumpet)
plt.title("trumpet")
```
Resultant plots:

![image](https://github.com/user-attachments/assets/ea707c1c-62c7-4723-a618-7f86d05132c3)

![image](https://github.com/user-attachments/assets/1180e468-d601-4cf5-887e-f4beb19b76be)

Now we run our Fourier transforms.
```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)
```
```python
# calculate the time array
timearr = np.arange(len(piano))/44100
# calculate dt
dt = timearr[1] - timearr[0]
# convert the output from rfft to a frequency spectrum
freq = np.fft.rfftfreq(len(timearr), d = dt)

# plot power vs frequency for piano
plt.figure()
plt.plot(freq,Ppiano)
plt.title("piano")
plt.xlabel("frequency")
plt.ylabel("power")
# plot power vs frequency for trumpet
plt.figure()
plt.plot(freq,Ptrumpet)
plt.title("trumpet")
plt.xlabel("frequency")
plt.ylabel("power")
```
Resultant plots:

![image](https://github.com/user-attachments/assets/c410b7a1-6ac3-4f5e-9184-7a4b565cdd04)

![image](https://github.com/user-attachments/assets/8d4c25e3-ca36-4014-afa7-26e605c02e9f)

Both of the instruments are playing the same musical note (determined from the peak of the Fourier transforms) although they have different shapes in the graphs.

## Creating a Fourier Transform
The discrete Fourier transform equation is given by:

$$\sum_{t=0}^{N}f(t)e^{-2\pi ift/N}dt$$

We can define a function to calculate for each time step given an array of times.
```python
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  from numpy import zeros
  from cmath import exp,pi
  N = len(y)
  c = np.zeros(N//2+1,complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*m*n/N)
  return c
```