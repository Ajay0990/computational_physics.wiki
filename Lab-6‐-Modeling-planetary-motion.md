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

## Running the program:
We used these initial values and ran the main function:
```python
x0 =  1
y0 =  0
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 1# time in years
dt = 0.01# time step in years

main(x0,y0,v0x,v0y,tmax,dt, cromer = True)# call main
```
With these values we get these plots: 
![image](https://github.com/user-attachments/assets/c9b894ad-18b5-43ff-b54f-0b24ffa97cca)

These plots shows the path of the Earth orbiting the sun.

Modifying the initial velocity to  2*np.pi+1, we see these plots:
![image](https://github.com/user-attachments/assets/550a298d-9df2-4a78-8030-fe3834437627)

We can see the the orbit becomes larger and we see that the other plots have some fluctuation. 

But now decreasing the velocity to: 2*np.pi - 1
we see: 
![image](https://github.com/user-attachments/assets/a5b361f5-5ca4-4ff6-b044-292f31c262d6)
Notice how the orbit becomes smaller and the other graphs now seem to have what looks like sinusoidal waves. 

Now returning the velocity to normal and increasing tmax, in this case I increased it to 4 years, we see these plots:
![image](https://github.com/user-attachments/assets/20cff37e-383d-40b8-a8a8-846496020700)

I'm only going to include the 4 year version of the plots because as you can see, the panet stays in the same orbit and the system shows that the orbit of the planet is stable.

## Euler vs Euler-cromer method:

Previous plots showed what the orbit looks like while using the Euler-Cromer method. Now we will see what happens when we use the Euler method to model the system:
![image](https://github.com/user-attachments/assets/52e6d7df-0d43-407d-bc1b-067c120b9c84)
One of the most appealing things that you may notice is the spiral in the first graph. We see that by modeling with the Euler method, it simulates the system, showing that the orbit is not stable and the planet spirals further and further away from the sun. 

## Adapting the model to accommodate other planets:

I chose to adapt my model to Mercurey, however it can be adapted to other planets, just by changing the e, a, mp, and tmax values. 
the code for this looked like
```python
e=0.206
a=0.39
G = 6.6743E-11
msun = 2E33
mp = 2.4E23
rmax = a*(1+e)
v = 2*np.pi*np.sqrt((1-e)/a*(1+e)*(1+(mp/msun)))

x0 = 0.39
y0 = 0
v0x = 0
v0y = v
tmax = 0.25
dt = 0.01

main(x0,y0,v0x,v0y,tmax,dt, cromer = True)
```
We are able to model the motion of other planets by using the values above to calculate the maximum distance that the planet revolves at, and we calculate the value of v which is inputted as v0y. 

This generated these plots:
![image](https://github.com/user-attachments/assets/1901ee93-35ed-4387-b974-38cac381595e)

We can see that the orbit for Mercury is smaller than the orbit of the sun and we also notice that the time it takes to revolve around the sun is less than the time it takes for the Earth to revolve around the sun. 