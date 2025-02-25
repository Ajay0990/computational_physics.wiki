# Overview:

Part 1: Visualize Data and Determine Analytic Solution
- Plot data of mass oscillating on a spring
- determine the analytic solution

Part 2: Model Motion with the Euler Method
- Implement the Euler method
- Compare Euler solution with your analytic solution
- Plot the energy of the Euler solution vs time.

Part 3: Model Motion with the Euler-Cromer Method
- Implement the Euler-Cromer method
- Compare Euler-Cromer solution with your analytic solution
- Plot the energy of the Euler solution vs time.

## Goal:
The goal of this lab was to learn how to use the Euler Cromer method and why it is useful. 

# Background
When calculating using the Euler method, simple harmonic motions such as the spring and mass system shows that the system gains energy over time. 
Because of this, we need to use the Euler Cromer method which shows us a more realistic simulation of the system wehre we see that the oscillation loses energy over time and begins to return to rest. 


The first thing we did in this lab was to import data of spring and mass oscillations. This was done by using !wget:
```python
!pip install wget
import wget

!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv


# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
```
Astropy was used to read the data from the file. 

The data was saved by assigning names to it:
```python
# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
position = position - np.mean(position)
```

we plotted position vs time to see how the oscillation looked, it turned out to look like this:
![image](https://github.com/user-attachments/assets/744c4aa3-8273-45ab-a0c0-67111ba4167c)


From looking at this graph, we determined the parameters of amplitude and period. A = 0.04 and T = 0.75.
Since we know T, we calculated angular frequency by using omega = 2*pi/T. 

We then made a function to calculate the position of the simple harmonic oscillator:
```python
def pos(A,omega,phi,t):
  #calculates position(x) using
  x = A*np.cos((omega*t)-phi)
  return x
```
By using this function, we calculated position and plotted it versus time: 
![image](https://github.com/user-attachments/assets/14e7f2b5-8feb-4ab6-93d5-b4a3e7ca3c70)

## Euler method
For the second part of the lab, we modeled motion using the Euler method:

First we made a function for acceleration: 
```python
def acceleration(k,m,x):
 acc = (-k*x)/m
 return acc
```

As usual, in order to model the euler method in python, we have to make lists for the parameters, we did this by making a function called initialize which will return empty lists to be used in the calculate function that we will have. 
```python
def initialize(x0,v0,tmax,dt):
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
```
The calculate function takes in the lists from the initialize function and calculates the values of time, position, and velocity. 
```python
def calculate(time, position, velocity, k, m,dt):
  for i in range(1,len(time)):
    time[i] = time[i-1] + dt
    velocity[i] = velocity[i-1]+acceleration(k,m,position[i-1])*dt
    position[i] = position[i-1] + velocity[i-1]*dt+0.5*acceleration(k,m,position[i-1])*dt**2
  return time, position, velocity
```

Now that we have these functions set up, we used thse values:
```python
x0 = 0.04
vx0 = -0.32
A = 0.04
m = 0.15
k = 10.527
T = 0.75
dt = T/100
tmax = 3.75
```
which resulted in this plot:![image](https://github.com/user-attachments/assets/c1a0f169-5855-4c21-9ffb-888d9cb8bd67)


## conservation of energy
from the data that we calculated that created the last plot, we utilized the equation for conservation of energy where energy is equal to kinetic energy + potential energy. 
```python
time, position, velocity = initialize(x0,vx0,tmax,dt)
time, position, velocity = calculate(time, position, velocity, k, m, dt)
e = (0.5*m*velocity**2)+(0.5*k*position**2)
plt.plot(time,e)
```
from calculating the energy, we see this plot of energy vs. time:
![image](https://github.com/user-attachments/assets/5e552d82-fec8-46b3-a67f-07bb0cfa2311)

From this plot, we see that the system is gaining energy as time goes on which is not what we would expect from releasing a mass connected to a spring. 

## Euler cromer method:
The Euler cromer method will be a better model of the mass on a spring. We can say this because it shows a more accurate representation sue to the fact that the system is not gaining energy over time. 
For this method, we had to modify the calculate function by removing the -1 from i-1 in the velocity component of the position formula. 
```python
def euler_cromer_calculate(time, position, velocity, k, m, dt):
  for i in range(1,len(time)):
      time[i] = time[i-1] + dt
      velocity[i] = velocity[i-1]+acceleration(k,m,position[i-1])*dt
      position[i] = position[i-1] + velocity[i]*dt+0.5*acceleration(k,m,position[i-1])*dt**2
  return time, position, velocity
```

Now the plot for energy vs time look like: 
![image](https://github.com/user-attachments/assets/0ba427f0-9862-40ac-aa2f-72e9ea77afce)


this is more accurate for this system because it shows that energy is lost, which would mean that eventually, the spring and mass system will come to rest. This plot of velocity and position also suggests this: 
![image](https://github.com/user-attachments/assets/5c6e7e7e-3045-4d53-9cdf-9c2c50545ec0)


## Bonus
In the bonus section of this lab, we explore a dampening force. Dampening force is modeled by: 𝐹𝑑𝑎𝑚𝑝𝑖𝑛𝑔=−𝑏𝑣𝑥. 
to implement the dampening force, we have to modify the acceleration function:
```python
def acceleration(k,m,x, b,v):
  acc = (-k*x)/m -(b*v)/m
  return acc
```

To see the effects, we tried different values of b and plotted them: 
![image](https://github.com/user-attachments/assets/79e507a3-77e0-4413-a89d-9b783214e7e9)

This plot shows that higher values of b increases the dampening force and reduces oscillations. Which is why the red line balances out so quickly. 

