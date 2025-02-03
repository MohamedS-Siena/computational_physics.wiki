# Goal
The goal of this lab is to introduce the basic plotting and visualization functions that we will use throughout the semester.

# Overview
Topics covered in this lab:
* Reading in data and plotting it
* Polar plot
* Displaying an image
* Fitting a straight line to data
* Histogram of Data
* Multi-panel plot
* 3D plot

Some examples are provided below:

## Reading in data and plotting it
To download dataset:
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
```
Prints the contents of the download:
```python
# check out the contents of your current directory using
!ls
```
Reading data from dataset and assigning columns of data to a variable:
```python
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]
```
Scatterplot:
```python
# plot again using the scatter plot command,
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.
plt.scatter(temp,mag,c=temp)
plt.xlabel("temperature (K)")
plt.ylabel("magnitude")
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/5824ec72-3012-4f07-9a95-21b753092787)

## Polar plot
```python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0,2,200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2*np.pi*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/e1d787bf-5823-44ed-b449-9d3018d2bc9a)

## Displaying an image
Importing image from computer:
```python
# code to plot your second image here
from google.colab import files
uploaded = files.upload()
```
Loading image from filename:
```python
myimage = image.imread("USTA headshot.jpg")

plt.imshow(myimage)
```
Returns the following image:

![image](https://github.com/user-attachments/assets/2e9c29b4-2564-4b5a-9878-130b60847408)

## Fitting a straight line to data
```python
# enter your code here
# first create a series of comments to describe what your code will do
# then develop the code
data = np.loadtxt("http://www-personal.umich.edu/~mejn/cp/data/millikan.txt") #reads data and saves it to "data"
freq = data[:,0] # frequency in Hz
volt = data[:,1] # voltage in V

plt.figure()
plt.scatter(freq,volt) #data points
c = np.polyfit(freq,volt,1) 
xline = np.linspace(min(freq),max(freq),100)
yline = np.polyval(c,xline)
plt.plot(xline,yline,c="red") #plots best-fit line
print("h =",c[0])
print("phi = ",c[1])
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/dd5f0b88-1803-4691-b1db-d8b55e229796)

## Histogram of data
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(np.mean(gauss_values),c="red")

# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),c="green",ls="--")
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),c="green",ls="--")

# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
# they stay about the same
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/2f15538f-a422-4de9-9c73-9b23987b4412)

## Multi-panel plot
```python
# Your code here
theta = np.linspace(0,2*np.pi,100)
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta))
plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))
plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))
plt.subplot(2,2,4)
plt.plot(theta,np.sin(theta))
plt.plot(theta,np.cos(theta))
plt.plot(theta,np.tan(theta))
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/ab7cf219-9c7a-4679-be8d-5c36572bd448)

## 3D plot
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title("Earth's position relative to the universe")
```
Returns the following plot:

![image](https://github.com/user-attachments/assets/75d67ff9-9609-4b90-a882-3b062ba8c22e)