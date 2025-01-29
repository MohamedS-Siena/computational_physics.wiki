# Goal
To review basic python functions and commands to reinforce understanding.

# Overview
Topics covered in this lab:
* Formatted Printing
* Lists
* Loops
* Conditionals
* Functions
* Plots

Some examples below:
## Formatted printing
```python
# print pi to 5 decimal places
print(f"pi is approximately equal to: {pi:.5f}")
```
## Lists
Creating a list:
```python
fib = [1,2,3,5,8,13,21,34,55,84]
```
Printing a specific value within the list:
```python
# Print the second entry in the list fib.
print({fib[1]})
```
## Loops
While loop:
```python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
x = -2
while x<10:
  x = x+2
  print(x)
```
For loop:
```python
# Use a for loop with the range function to print out the even numbers from 0-10 (inclusive)
y = [0,1,2,3,4,5,6,7,8,9,10]
for y in y:
  if y % 2 == 0:
    print(y)
```
## Conditionals
If-Else statements:
```python
# Test whether or not 18/2 is the same as 36.0/4.0
x = 18/2
y = 36.0/4.0
if x == y:
  print("same")
else:
  print("not same")
```
## Functions 
Defining and calling functions:
```python
# Your code here
def feet2miles(x):
  x = x/5280
  return x


# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
## Plotting
Making plots for kinematic problems:
```python
# Your code
t = np.linspace(0,10)
g = -9.81
v = 15-9.81*t
y = 50+v*t+1/2*g*t**2
plt.figure()
plt.subplot(3,1,1)
plt.axhline(g)

plt.subplot(3,1,2)
plt.plot(t,v)

plt.subplot(3,1,3)
plt.plot(t,y)
```
Resultant plot:

![image](https://github.com/user-attachments/assets/334169ef-6336-435a-a000-9e3566e0b75f)


