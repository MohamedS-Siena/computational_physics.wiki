# Goal
We want to visualize the motion of planets around a star. To do so we utilize the Euler-Cromer method we explored in Harmonic Motion. This is applied first to a two-body system, then a three-body system later. 

# Overview 
In order to visualize a two-body system of the Earth and the Sun, we define necessary functions. We then combine those functions into one main function to allow for easier alteration of our initial values. After creating our main function, we can alter the initial values to observe changes in the orbital motion. The procedure is as follows:
* Creating and running our main function
* Modifying initial velocity
* Verifying the stability of our model
* Observing differences in Euler versus Euler-Cromer
* Adapting the model to other planets
* Three-body system

## Main function
Let's start with our necessary internal functions. Starting with the initialize function:
```python
def initialize(x0,y0,v0x,v0y,tmax,dt):
  '''
  takes initial position (x,y) and velocity (vx,vy) values, max time, time steps
  sets up empty arrays for position and velocity with initial values
  returns empty arrays
  '''
  nsteps = int(tmax/dt)
  tarr=np.zeros(nsteps)
  xarr=np.zeros(nsteps)
  yarr=np.zeros(nsteps)
  vxarr=np.zeros(nsteps)
  vyarr=np.zeros(nsteps)
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y
  return tarr,xarr,yarr,vxarr,vyarr
```
Then our distance function (this is necessary for our calculate function):
```python
def distance(x,y):
  '''
  takes postion values (x,y)
  calculates radius
  returns radius
  '''
  r = np.sqrt(x**2+y**2)
  return r
```
Next our calculate function. We determine this based on the gravitation force given by:
$$F_G=\frac{GM_SM_E}{r^2}$$
To simplify our results we use appropriate units (AU and yrs).
```python
def calculate(tarr,xarr,yarr,vxarr,vyarr,dt,cromer=True):
  '''
  takes in empty arrays from initialize function, dt, and optional cromer conditional
  fill arrays with values using euler cromer or euler method
  returns filled arrays (t,x,y,vx,vy)
  '''
  for i in range(1,len(tarr)):
    r=distance(xarr[i-1],yarr[i-1])
    tarr[i] = tarr[i-1]+dt
    vxarr[i] = vxarr[i-1]-4*np.pi**2*xarr[i-1]/r**3*dt
    vyarr[i] = vyarr[i-1]-4*np.pi**2*yarr[i-1]/r**3*dt
    if cromer==True:
      xarr[i] = xarr[i-1]+vxarr[i]*dt
      yarr[i] = yarr[i-1]+vyarr[i]*dt
    else:
      xarr[i] = xarr[i-1]+vxarr[i-1]*dt
      yarr[i] = yarr[i-1]+vyarr[i-1]*dt
  return tarr,xarr,yarr,vxarr,vyarr
```
Plots function:
```python
def make_plots(tarr,xarr,yarr,vxarr,vyarr):
  '''
  makes the plots:
    y vs x
    x vs t, y vs t, r vs t
    vx vs t, vy vs t, v vs t
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.plot(0,0,"ro")
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel("x (AU)")
  plt.ylabel("y (AU)")

  plt.subplot(1,3,2)
  plt.scatter(tarr,xarr,label="x")
  plt.scatter(tarr,yarr,label="y")
  plt.scatter(tarr,distance(xarr,yarr),label="r")
  plt.xlabel("t (yr)")
  plt.ylabel("position (AU)")
  plt.legend()

  plt.subplot(1,3,3)
  plt.scatter(tarr,vxarr,label="vx")
  plt.scatter(tarr,vyarr,label="vy")
  plt.scatter(tarr,distance(vxarr,vyarr),label="v")
  plt.xlabel("t (yr)")
  plt.ylabel("velocity (AU/yr)")
  plt.legend()
```
Finally, we combine these functions into the main function:
```python
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  tarr,xarr,yarr,vxarr,vyarr=initialize(x0,y0,v0x,v0y,tmax,dt)
  tarr,xarr,yarr,vxarr,vyarr=calculate(tarr,xarr,yarr,vxarr,vyarr,dt,cromer=cromer)
  make_plots(tarr,xarr,yarr,vxarr,vyarr)
```
Now we can choose our initial values and run our function:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi# initial y velocity in AU/yr
tmax = 1# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
Resultant plot:

![image](https://github.com/user-attachments/assets/ca39abf0-b048-4f46-a852-3685cdab02ea)

## Modifying initial velocity
Increasing the initial velocity by 1:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi+1 # initial y velocity in AU/yr
tmax = 1.9# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/7c26b781-cb78-46ff-aabb-a93fad7bf415)

Decreasing the initial velocity by 1:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi-1 # initial y velocity in AU/yr
tmax = 0.7# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/3199efb6-f06e-455f-acb4-100e34636958)

Increasing the initial velocity allows the Earth to get further away from the Sun, but its reaches a minimum speed at its furthest distance. Decreasing the initial velocity allows the Earth to get closer to the Sun, but its reaches a maximum speed at its closest distance.

## Stability of the model
We simply increase the maximum time the program is run:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/48e83947-5869-4960-9a7e-fc340f1853ec)

Radius and velocity functions are continuous and repeating, so our model is stable.

## Euler vs Euler-Cromer
Using the argument we've built in our calculate function, we can generate plots for the Euler Method.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=False)
```
![image](https://github.com/user-attachments/assets/bcd0ac54-6fb0-4fe6-805e-47c28c18f4e0)

We can see that the orbit is not stable with the Euler Method.

## Other planets
Mass does not play a role in our calculate function, so we only need to adjust the initial position and velocity. This is done for Jupiter.
```python
# jupiter
a = 5.2/(1+0.048)
v = 2*np.pi*np.sqrt((1-0.048)/5.2*(1+((1.9*10**27)/(1.99*10**30))))

x0 = 5.2 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = v # initial y velocity in AU/yr
tmax = 11# time in years
dt = 0.01# time step in years


# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
![image](https://github.com/user-attachments/assets/211818b5-d343-4aa9-86c2-59bf1a87b385)

## Three-body system