
## goal
The goal of this lab is to use the Euler method to model a system that are changing with time. 

If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview
In this lab, we will use the euler method to calculate the trajectory of a cannon ball. We wil also include the effects of air resistance and show how it affects the path of the projectile throughout different launch angles. 

The first thing we had to do was to define the conditions of this system such as the mass of the cannon ball, the size, acceleration, etc. 
```python
# enter the mass, radius of cannon ball
m = 50 # what is a good value for the mass of a cannon ball in kg
r = 0.3#radius of cannon ball

# enter acceleration
g = 9.81

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.01
```

To calculate air resistance, we used the formula B2=0.5*C*rho*A. Where C is a constant, rho is the densit of air, and A is the cross-sectional area of the cannon ball. 
```python
C = 0.5
rho = 1.225
A = np.pi*r**2
B2 = 0.5*C*rho*A
```

Now that we know air resistance, we can calculate the acceleration in the y direction. Because the cannon ball will change direction at a point in the flight, we have to account that the drag will also have to change its direction since drag opposes motion. So we have a_drag_y = -B2/m * v*vy. And the total acceleration in the y direction is acceleration due to drag + acceleration due to gravity. 
```python
def ay(v,vy,m,B2):
  #acceleration of y
  adrag = -(B2/m)*v*vy
  gravity = -9.81
  ay = adrag + gravity
  return ay
```

Because we have drag, there will also be acceleration in the x direction. For this, we will use a similar formula as we did for acceleration do to drag in the y direction:
```python
def ax(v,vx,m,B2):
  #calculate acceleration of x
  adrag = -(B2/m)*v*vx
  ax = adrag
  return ax
```

Because we are unable to estimate an exact time that the projectile will hit the ground, we have to use a function where it will calculate the values for velocity and the positions in x and y until it hits the ground. So we have a function that will append the vlaues into a list until  the object hits the gorund:
```python
def calculate(x0,y0,v0x,v0y,dt):
  #calculates x and y positions and velocities.
  i=1
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  v = [v0]


  while(y[i-1]>=0):
    x.append(x[i-1] + vx[i-1]*dt)
    y.append( y[i-1] + vy[i-1]*dt)
    vx.append( vx[i-1] + ax(v[i-1],vx[i-1],m,B2)*dt)
    vy.append( vy[i-1] + ay(v[i-1],vy[i-1],m,B2)*dt)
    v.append( np.sqrt(vx[i-1]**2 + vy[i-1]**2))
    i=i+1


  return x,y,vx,vy

```

Plotting the results from running this function, we get this graph of x and y positions:
![image](https://github.com/user-attachments/assets/25bf9d4f-3ad2-47c0-be34-f813833ee340)

But since we have air resistance, we tried different starting angles to see how it affects the trajectory. For this, we made an array of angles ranging from 15 degrees to 75 degrees in 15 degree increments. the code for this is shown below:
```python
theta0_deg = np.arange(15,90,15)
#makes array for angles and inputs them into calculate function to create values for x and y positions for each angle.
theta0 = np.radians(theta0_deg)
for i in range(len(theta0)):
  v0xi = v0*np.cos(theta0[i])
  v0yi = v0*np.sin(theta0[i])

  x,y,vx,vy = calculate(x0,y0,v0xi,v0yi,dt)
  plt.plot(x,y, label = f'{theta0_deg[i]:.2f} degrees')
plt.legend()
plt.xlabel("x(m)")
plt.ylabel("y(m)")
plt.title("trajectory of projectile")
```

which generated this plot: ![image](https://github.com/user-attachments/assets/5ca03313-0d08-4bda-9327-70005ecd22a8)

As you can see, 45 degrees with air resistance no longer yields the greatest distance. because of air resistance, 30 degrees was the angle that the projectile landed the furthest away. 