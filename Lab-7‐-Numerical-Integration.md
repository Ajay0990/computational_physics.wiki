# Overview:

Part 1: Write a function to Implement the Trapezoid integration method. 
Part 2: Calculate the Area Under the Half Circle
Part 3: Integral of the Gaussian Distribution
Part 4: Using Python Built-In Functions
Part 5: Calculating Area Using Monte Carlo

# Goal: 

The goal of this lab was to write functions to implement numerical integration and compare the result to those that are built-in to python. 

# Background:

There are many techniques to integration. For this lab, we will use the trapezoid method to estimate the area under a curve. This can be tested by finding the area of shapes such as a half-circle, which will allow us to estimate if our function is accurate or not. 

## Writing a function to implement the trapezoid integration method:

The function that I wrote to integrate using the trapezoid method was:
```python
def trap(x,y):#calculates the area of the trapezoids from x and y
  A=0
  for i in range(1, len(x)):
    A += 0.5*((y[i]+y[i-1])*(x[i]-x[i-1]))
  return A
```
This function takes in x and y and integrates over the length of x. The function uses the area of a trapezoid for each step of x to find the total area under the desired line. 

## calculating the area under a circle:

In order to create a circle, we must have x and y values so I made this function:
```python 
def mycircle(x,r=2): #calculates y from r and x
  y = np.sqrt((r**2)-(x**2))
  return y
```
This function creates y values to be plotted against the x values to make a circle. 

To make a circle, I used np.linspace to create a circle that has x-values that range from -2 to 2, creating a half circle. Since the area of a circle is known as pi*r^2, and we have a half-circle, the area of our circle will be 1/2*pi*2^2 which will be equal to 2*pi. when we put our values of x into our functions, we see that the area calculated based on or functions is 6.27643 which is close to the value of 2*pi. 
Calculating the percent error of our function, we see that the percent error is 2.8301998414553408e-14 percent. 

Next, we explored what would happen if we increased the amount of steps in our x-values. We increased the steps to 1000 instead of 100. By doing this, we saw that the percent error is 0.00000 percent. The percent error was so small that it was rounded to 0. 



## Gaussian distribution

The next test we did was to test the gaussian distribution. In order to make the Gaussian distribution, I made this funtion: 
```python 
def mygauss(x,mean,sigma):
  fx = 1/(np.sqrt(2*np.pi)*sigma) *np.exp(-0.5*((x-mean)/sigma)**2)
  return fx
```
This function will than be later used to come up with the values of y when given x in order to make a gaussian distribution plot. 
with the function made, we used the function that we made to find the area under the curve along with np.trapezoid to find the area so we can compare our function. The code for this is shown below:
```python
sigma = 1
x = np.linspace(-1*sigma,1*sigma,1000)
y = mygauss(x,0,1)
a = trap(x,y)
atheo = np.trapezoid(y,x)
plt.plot(x,y, 'bo')
print(atheo)
print(a)

error = (a-atheo)/atheo*100
print(f'the percent error is {error:.5f} percent')
```
From this, we get that the percent error is 0.000 percent. This means that the function that we made earlier is accurate. 
This test was also conducted with sigma values of 2 and 3, each of the yielding the same percent error. 


## Using python built-in functions:

In order to access built-in functions, we have to import scipy.integrate. 
We made another circle and gaussian curve where we will use scipy.integrate.trapezoid and use the previous methods to compare the built-in function with expected values. 

For the half circle, my code looked like:
```python
x = np.linspace(-2,2,100)
y = mycircle(x)
# call scipy.integrate.trapezoid to perform the integration
area = scipy.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
error = abs((area-(2*np.pi))/(2*np.pi))*100
print(f'the calculated area was {area}, the expected answer is {2*np.pi} the percent error is {error}')

```

The percent error from this was 0.107 percent. 

For the Gaussian distribution, the code that I wrote looks like
```python
sigma = 1
x = np.linspace(-1*sigma,1*sigma,1000)
y = mygauss(x,0,1)

# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
area = scipy.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
error = (area-(np.trapezoid(y,x)))/(np.trapezoid(y,x))*100
print(f'the calculated area was {area}, the expected answer is {np.trapezoid(y,x)} there is a {error} percent error')
```
The percent error of this was 0.0 percent. 

## Monte Carlo:

To do the Monte-Carlo analysis, we made a function where we will plot the line for a half circle and the points in the circle will be blue, the points outside the circle will be red. To do this, I made this code:
```python
def mcintegrate(visualize=False):
  plt.figure()
  xrandom = np.random.uniform(low=-2,high = 2, size=100000)
  yrandom = np.random.uniform(low=0,high=2,size = 100000)
  x1=np.linspace(-2,2,100)
  y= mycircle(x1)
  plt.plot(x1,y,'k-', label = "function")
  if(visualize == False):
    return 0
  else:

    y = mycircle(xrandom)
    ix = []
    iy = []
    ox = []
    oy = []
    for i in range(0,len(xrandom)):
      if yrandom[i] <= y[i] :
        ix.append(xrandom[i])
        iy.append(yrandom[i])
        plt.plot(xrandom[i],yrandom[i],'bo')
      if yrandom[i] >= y[i] :
        ox.append(xrandom[i])
        oy.append(yrandom[i])
    area = len(ix)/len(yrandom)*8
    plt.plot(ix,iy,'bo', label = "GOOD")
    plt.plot(ox,oy,'ro', label = "BAD")
  plt.legend()
  plt.title(f'area = {area}')
```
The resulting plot looked like: 
![image](https://github.com/user-attachments/assets/11d9bfd8-3f12-415d-a516-cba84fe8b249)

This plot was with 100000 generated points. 
