# Goal
The aim of this lab is to take data from the Mexico City Earthquake of 1985 and analyze the waveform using a Fourier transform to determine the root cause of its destructive impact. 

# Overview
The 1985 earthquake in Mexico City caused many casualties, so this disaster must be studied so that we can mitigate loss from earthquakes in the future. Utilizing the methods applied in the previous lab we can take the Fourier of the earthquake wave. The we can make observations based on what we find. This lab's procedure is as follows:
* Read in Earthquake Data and Initial Analysis
* Read in 1985 Earthquake Data and Analysis
* Results

## Read in Earthquake Data and Initial Analysis
Before we look into the Mexico City earthquake, we need to look at how the earthquake originated and how rare such an earthquake is. First we import data on earthquakes over 2.5 magnitude between 1984 and 1986:
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```
From this data we can visualize the geographical locations that these earthquakes originate.
```python
plt.scatter(equakes["longitude"],equakes["latitude"],s=equakes["mag"])
plt.xlabel("longitude")
plt.ylabel("latitude")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/72c999a4-0757-4bc4-98d6-ef222b6a55e1)

The large majority of these earthquakes lie on the fault lines of Earth: where tectonic plate movements cause seismic activity.

We are also interested in the distribution of the magnitude of these quakes:
```python
mybins = np.arange(2,9,0.5)
plt.hist(equakes["mag"],bins=mybins)
plt.yscale('log')
plt.xlabel("magnitude")
plt.ylabel("# of quakes")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/716054e3-cd02-4845-9916-eb03a5ab1861)

Note that the count is in logarithmic scale. The Mexico City earthquake had a magnitude of 8. According to this data, a magnitude 8 earthquake is 0.01% of the total number of earthquakes in this dataset.

## Read in 1985 Earthquake Data and Analysis
First, just as before, we need to read in the data:
```python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

mexico = Table.read('mex1985_waveform.csv')
```
Now we can plot the amplitudes of the displacement, velocity, and acceleration over time:
```python
plt.figure(figsize=(10,8))
plt.subplots_adjust(hspace=0.4)
plt.subplot(3,1,1)
plt.plot(mexico["time"],mexico["displ"])
plt.ylabel("displacement (cm)")

plt.subplot(3,1,2)
plt.plot(mexico["time"],mexico["vel"])
plt.ylabel("velocity (cm/s)")

plt.subplot(3,1,3)
plt.plot(mexico["time"],mexico["accel"])
plt.ylabel("acceleration (cm/s^2)")
plt.xlabel("time (s)")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/044476e7-caa1-4d7a-b8dc-d631f64c2507)

Based on the graphs, the oscillation period of the earthquake looks to be about 10 seconds.

Next we conduct our Fourier transform.
```python
accel_ft = np.abs(np.fft.rfft(mexico["accel"]))
vel_ft = np.abs(np.fft.rfft(mexico["vel"]))
displ_ft = np.abs(np.fft.rfft(mexico["displ"]))

dt = mexico['time'][1]-mexico["time"][0]
N = len(mexico["time"])
freq = np.fft.rfftfreq(N, d=dt)
```
Now we plot versus the frequency:
```python
plt.figure()
plt.subplot(3,1,1)
plt.plot(freq,displ_ft)
plt.ylabel("displacement")

plt.subplot(3,1,2)
plt.plot(freq,vel_ft)
plt.ylabel("velocity")

plt.subplot(3,1,3)
plt.plot(freq,accel_ft)
plt.ylabel("acceleration")
plt.xlabel("frequency")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/5e0a06cd-2846-49b3-b3f8-3a145243f265)

We are only concerned with the portion that contains the peak of the Fourier, so we zoom in:
```python
plt.figure()
plt.subplot(3,1,1)
plt.plot(freq,displ_ft)
plt.ylabel("displacement")
plt.xlim(0,1)

plt.subplot(3,1,2)
plt.plot(freq,vel_ft)
plt.ylabel("velocity")
plt.xlim(0,1)

plt.subplot(3,1,3)
plt.plot(freq,accel_ft)
plt.ylabel("acceleration")
plt.xlabel("frequency")
plt.xlim(0,1)
```
Resultant plot:

![image](https://github.com/user-attachments/assets/4775ca17-293a-4520-8bae-350a6a0bb436)

From the graphs, we see that at 0.5 Hz the amplitude is max and the total range of the peak amplitudes is between 0 and 1 Hz.

We also create a graph of the amplitude of acceleration versus the period, given by $T = \frac{1}{f}$:
```python
period = 1/freq[1:-1]
plt.plot(period,accel_ft[1:-1])
plt.ylabel("acceleration")
plt.xlabel("period")
plt.xlim(0,10)
plt.title("Q6")
```
Resultant plot:

![image](https://github.com/user-attachments/assets/f86f7da5-6345-41bb-bf74-904300b6b510)

## Results
The scaling relation between resonant period and the number of stories in a building is:

$$T_0 = 0.1N_{stories}$$

So from the 'Q6' graph, we see that the peak is at 2 which corresponds to 20 stories. So, buildings that are 20 stories resonate with the earthquake. As a preventative measure against earthquakes in the future, the city should make buildings less than 20 or greater than 30 stories --should be relatively safe.
