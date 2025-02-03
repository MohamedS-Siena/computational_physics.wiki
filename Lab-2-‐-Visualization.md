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
