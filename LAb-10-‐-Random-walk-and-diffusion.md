## overview
In this lab, we use numpy random feature to make a simulation of random walking, which can be used to model diffusion. 


# Random Numbers 

To practice using random numbers, we will make a function to simulate rolling a die. the function that we made to simulate rolling a die was: 
```python
def rolldie():
  die = np.random.randint(1,7)
  return die
``` 
 
We made three plots of rolling the die, 10, 100, and 1000 times: 
![image](https://github.com/user-attachments/assets/e3d0aedc-becc-4cfe-8800-c644c9b60946)



# Random walkers in one dimension

We started off with modeling random walking in one dimension. This was done by making a function called randomwalker:

```python
def randomwalker(Nsteps=100,stepsize=1):
  '''
  creates a random position array of 'Nsteps' length with step size of 'stepsize'
  '''
  x=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    direct=np.random.random()
    if direct<0.5:
      x[i]=x[i-1]-stepsize
    else:
      x[i]=x[i-1]+stepsize
  return x
```

To show that the walk is indeed random, we plotted two random walkers on the same plot, each of them taking 100 steps:
![image](https://github.com/user-attachments/assets/71630215-5232-46af-9dd9-97a9946d0f4e)


Next, we calculated the mean square distance for an ensemble of the walkers. This is done by using this code:
```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum=np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(0,Nwalkers):
# after each call, square the x values that are returned and add them to xsum
  x = randomwalker(Nsteps)
  xsq_sum+=x**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave=xsq_sum/Nwalkers
```

Then we plotted this to see the the mean square distance vs number of steps:

![image](https://github.com/user-attachments/assets/099f2ede-45d4-42e6-9fc9-25b594c4472e)

From this plot, we can see that there is a linear relationship between the number of steps and the mean square distance of the 500 walkers that we modeled. 

The best fit equation for the line was 𝑦=0.923𝑥+0.999. 

Next, we decided explore the relationship between step size and best-fit slope. This is done by using:

```python
slope=[]
for j in range(1,5):
  Nwalkers = 500
  Nsteps = 100
  # create an array xsq_sum to store 100 values of the x^2
  xsq_sum=np.zeros(Nsteps)
  # create a loop to call your function 500 times (or Nwalkers times)
  for i in range(0,Nwalkers):
  # after each call, square the x values that are returned and add them to xsum
    x = randomwalker(Nsteps,stepsize=j)
    xsq_sum+=x**2
  # once the loop is over, divide xsum by the number of walkers to get xsq_ave
  xsq_ave=xsq_sum/Nwalkers
  c=np.polyfit(np.arange(0,Nsteps),xsq_ave,1)
  line=np.polyval(c,np.arange(0,Nsteps))
  slope.append((max(line)-min(line))/len(line))
print(slope)
```
When I ran this code, step size 1 had a slope of 0.831546106930693, step size 2 had slope of 3.7068575049504955, step size 3 had a slope of 8.736010502970295, and step size 4 had a slope 15.454689837623766. 

We can see the relationship that when the step size is increased, the slope also increases. 

# Random walk in 2D

the function for random walking in 2D was:
```python
def randomwalker2d(Nsteps=100,stepsize=1):
  '''
  creates a random position array of 'Nsteps' length with step size of 'stepsize'
  '''
  x=np.zeros(Nsteps)
  y=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    directx=np.random.random()
    if directx<0.5:
      x[i]=x[i-1]-stepsize
    else:
      x[i]=x[i-1]+stepsize
    directy=np.random.random()
    if directy<0.5:
      y[i]=y[i-1]-stepsize
    else:
      y[i]=y[i-1]+stepsize
  return x,y
```

Running this function made a plot of x and y position that looked like:
![image](https://github.com/user-attachments/assets/effb2040-17fc-47d6-90df-9ea5fdef65c7)

Again finding the mean square of position vs step, we get a graph that looks like:
![image](https://github.com/user-attachments/assets/79d8f738-34ff-40fa-81e7-dde92dc7151a)

# Brownian motion:
Brownian motion simulates the motion of a particle in gas that undergoes random collisions with other gas particles. 
To model this, we will model a confined space and use our random walker function to make the function: brownian_motion:
```python
def brownian_motion(L=10, Nsteps=100):
    x = np.zeros(Nsteps)
    y = np.zeros(Nsteps)
    x[0] = L / 2
    y[0] = L / 2

    for i in range(1, Nsteps):
        dx = np.random.random() - 0.5
        dy = np.random.random() - 0.5

        x[i] = x[i - 1] + dx
        y[i] = y[i - 1] + dy


        while x[i] < 0 or x[i] > L or y[i] < 0 or y[i] > L:
            dx = np.random.random() - 0.5
            dy = np.random.random() - 0.5
            x[i] = x[i - 1] + dx
            y[i] = y[i - 1] + dy

    return x, y
```

plotting the result of running this function, the chart looked like: 
![image](https://github.com/user-attachments/assets/36d36d51-3b46-4567-bad5-39bde151bb97)

Increasing the amount of steps to 1000, we get:
![image](https://github.com/user-attachments/assets/6812f63e-fe79-4251-a59b-51cc7ebeb19c)

As you can see, the particle does not have a particular path that it follows, which is what we wold expect when it comes to a particle undergoing random collisions. 

# Animate Brownian motion

For this part of the lab, we had to animate the motion of the particle. 
This is done by importing some matplotlib features:
```python
from matplotlib.animation import FuncAnimation
from matplotlib import rc
```
To set up the animation code we did:
```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 1000
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian_motion(L,nsteps)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = [xrand[i]]
    ypos = [yrand[i]]
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=False)

# We need this so it doesn't draw an extra figure
plt.close()
```
The amount of steps is printed to make sure the animation will animate all the steps. Then this code generates the plot with the animation:
```python
rc('animation', html='jshtml')
anim_walker
```
