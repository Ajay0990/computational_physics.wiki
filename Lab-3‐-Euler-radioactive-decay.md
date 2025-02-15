# Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview

In order to use the Euler method to model radioactive decay, we did these steps:
- Write a function to set up the time and number arrays.  
- Write function to implement Euler calculation
- Visualizing results
- Investigating how the timesteps affect the accuracy of the approximation
# Background
1.) An ordinary differential equation is an equation that depends on a single independent variable. 

2.) A taylor expansion is used to approximate the value of a function at a specific point. 

3.) The Euler method is useful for approximating the solution for a function by taking small steps based on the derivative at that point. 

# Radioactive decay

For radioactive decay, We first made a function called initialize shown below:
```python
def initialize(N0,tau,tmax,dt): #function named initialize that takes in N0, tau, tmax,and dt. 
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t,n_nuclei
```

now that the initialize function sets up the variables t and n_nuclei, we made a function calles calculate to calculate the values corresponding to the radioactive decay:
```python
def calculate(t,n_nuclei,dt,tau):
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
  return t, n_nuclei
```
The t and n_nuclei lists will have values such that you will be able to plot shown here:
![image](https://github.com/user-attachments/assets/cb56a45f-b0ee-44c6-96cd-162897fda21e)

we also changed the value of dt for the functions and plotted them to see the differences which are shown in this graph:
![image](https://github.com/user-attachments/assets/4c37eec0-aa48-4d9a-9850-f319796e0ecc)

# Effects of air resistance on bicyclist. 
Furthermore, we used the euler method to calculate the the effects of air resistance on a bicyclist. 
To do this we made an acceleration finction:
```python 
def acceleration(p,m,v):
  a = p/(m*v)
  return a
```
then we made initialize and calculate functions similar to what we did in the radioactive decay functions. 
```python
def initialize(v0,tmax,dt):
  nsteps = int(tmax/dt)
  v = np.zeros(nsteps)
  t = np.zeros(nsteps)
  v[0] = v0
  return t,v

def calculate(t,v,dt,P,m):
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t, v
```

with the parameters:
```python
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
```
we came up with this graph:
![image](https://github.com/user-attachments/assets/f917dc35-3f43-4776-96b0-f57f37f43c68)


now to calculate with air resistance, we had to make a new function to get acceleration and calculate with air resistance:
```python
def accel_resist(P,m,v,B2):
  a = (P/(m*v))-((B2/m)*v**2)
  return a

def calculate_resist(t,v,dt,P,m,B2):
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t,v
```
using the same variables, we made this graph: 
![image](https://github.com/user-attachments/assets/8c023aee-509e-4505-9a2b-fca46bc44205)

in this graph, we can see how air resistance decreases the velocity of the bicyclist compared to the line without air resistance. 


