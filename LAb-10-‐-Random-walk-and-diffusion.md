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



