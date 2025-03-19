# Goal:
The goal of this lab is to model the motion of a planet orbiting a star. We will start by modeling the Earth's motion around the Sun, but we write the code in such a way that it can be easily adapted to model other 2-body systems.

# Overview: 

In this lab, we will:
- Write initialize function
- Write distance function
- Write calculate function 
- Write a function to make plots
- Write a main function
- Compare Euler vs Euler-Cromer method
- Adapt the model to accommodate other planets. 

## Initialize function:

The initialize function for this system looked like:
```python
def initialize(x0,y0,v0x,v0y,tmax,dt):
  #creates empty lists for x,y,vx,vy,and time. Puts x0,y0,v0y,v0x as the first values of the lists.
  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  xarr[0]=x0
  yarr[0]=y0
  vxarr[0]=v0x
  vyarr[0]=v0y
  return tarr, xarr, yarr, vxarr, vyarr
```
The purpose of this function was to create empty lists of time, x position, y position, x velocity, and y velocity. The size of these lists were determined by the amount of time steps which is determined by the maximum amount of time that will be calculated from the simulation. Which is tmax/dt. 

## Distance function:

The distance function for this system looks like:
```python
def distance(x,y):
  r = np.sqrt(x**2+y**2)
  return r
```
This function was determined with the thought that the sun stays at the same position and the planet moves around the sun which means the x and y position of the planet changes. From this, we take the x and y values, square them, add them together, and take the square root. This method is like the pythagorean theorem in which the "hypotenuse" is the distance r. 

## Calculate function:
The calculate function for this system was
```python
def calculate(tarr,xarr,yarr,vxarr,vyarr,dt, cromer = True):

  for i in range(1,len(tarr)):
    # calculate rse
    r = distance(xarr[i-1],yarr[i-1])
    tarr[i] = tarr[i-1] + dt
    ax = -4*np.pi**2*xarr[i-1]/r**3
    ay = -4*np.pi**2*yarr[i-1]/r**3
    vxarr[i] = vxarr[i-1] + ax*dt
    vyarr[i] = vyarr[i-1] + ay*dt
    if cromer == True:
      xarr[i] = xarr[i-1]+vxarr[i]*dt
      yarr[i] = yarr[i-1]+vyarr[i]*dt
    else:
      xarr[i] = xarr[i-1]+vxarr[i-1]*dt
      yarr[i] = yarr[i-1]+vyarr[i-1]*dt
  return tarr, xarr, yarr, vxarr, vyarr
```
In this function, we take in the lits from the initialize function and we use the distance function inside of this function. From this, we are able to assign values to the all the arrays and calculate for acceleration in the x and y directions. The acceleration values are used to help determine velocities in the x and y directions and the positions are determined based on the method we are using. If we are using the cromer method, we use the formulas for position that are adapted to fit the Euler-cromer method. Otherwise, we use the formulas that are adapted to correspond with the Euler method. The output of this function is the calculated time array, position arrays, and velocity arrays. 

## Make plots function:
The function to make plots for this system was
```python
def make_plots(tarr, xarr,yarr, vxarr, vyarr):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.plot(0,0)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel("x position")
  plt.ylabel("y position")

  plt.subplot(1,3,2)
  plt.scatter(tarr,xarr)
  plt.scatter(tarr, yarr)
  plt.scatter(tarr, np.sqrt((xarr**2)+(yarr**2)))
  plt.xlabel('time')
  plt.ylabel('position')

  plt.subplot(1,3,3)
  plt.xlabel('vx')
  plt.ylabel('vy')
  plt.scatter(tarr,vxarr)
  plt.scatter(tarr, vyarr)
  plt.scatter(tarr, np.sqrt(vxarr**2+vyarr**2))
```
This function takes in the lists that the calculate function outputs and makes plots with them. In this function, we made plots of x vs y position, time vs position, and time vs velocity. This function is able to take in the data and produce the plots along with the labels and position them in subplots. 

## Main function:

The main function that I wrote was:
```python
def main(x0,y0,v0x,v0y,tmax,dt, cromer = True):
  tarr,xarr,yarr,vxarr,vyarr = initialize(x0,y0,v0x,v0y,tmax,dt)
  tarr,xarr,yarr,vxarr,vyarr = calculate(tarr,xarr,yarr,vxarr,vyarr,dt, cromer = cromer)
  make_plots(tarr, xarr,yarr, vxarr, vyarr)
```
The reason why we use this function is to be able to put the values into one function and have everything be calculated and outputted as plots instead of manually running data trough multiple functions. In this function, we can see that we assign the values of t, positions, and velocities into the initialize function. Then we use the same variables into the calculate function, and finally we take those lists and put them into the pot function to make our plots. The output of this main function are the plots. 


