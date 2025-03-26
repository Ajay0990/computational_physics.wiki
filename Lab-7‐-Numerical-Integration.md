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




