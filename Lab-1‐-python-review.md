Goal of lab:
review:
-python syntax
-markdown
-formatted printing
-loops
-conditionals
-functions
-basic plotting

summary: 
In this lab, we fixed some code that did not work, learned how to edit text cells, using text such as bold and italics, making bulleted lists. Additionally using latex in the text cells to write equations. We practiced using formatted print statements, lists, append, loops, conditionals, functions, and plotting. 

# overview:
One example of formatted printing was:
```python
print(f"pi is approximately equal to: {pi:.5f}")
```

one example of lists and append was:
```python
num = []
num.append(16)
num.append(25)
num.append(121)
num.append(169)
num.append(225)
```
This created an empty list and added numbers to it. 

An example of loops that we practiced was: 
```python
y=[]
for i in range(1,1001):
  y.append(i*13)

print(len(y))
```

this was a loop where we addded 1000 numbers to a list and checked to see if we actually added 1000 numbers to the list. 

For conditions, one example was: 
```python
if 1/2 == 1.0/2.0:
  print('1/2 is equal to 1.0/2.0')
else:
  print('1/2 and 1.0/2.0 are not equal')
```
this compared two numbers to see if they were equal or not.

for functions, one function that I wrote was:
```python

def feet2miles(feet):
  m = feet/5280
  return m


# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
this function converts feet to miles.

for plotting, we generated this plot from a theoretical question of throwing a ball straight up with an initial velocity of 15 m/s whihc falls off of a 50 meter tall cliff. 

the code used to generate this plot was 
```python
t = np.linspace(0,3)
y0 = 50
v0 = 15
g = -9.81
v = v0+g*t
y = y0+v*t+1/2*g*t**2
v = v0+g*t

plt.figure()
plt.subplot(3,1,1)
plt.plot(t,v)
plt.ylabel('velocity')
plt.subplot(3,1,2)
plt.plot(t,y)
plt.ylabel('y position')
plt.subplot(3,1,3)
plt.axhline(g)
plt.ylabel('acceleration')
plt.xlabel('time')
```
![image](https://github.com/user-attachments/assets/f0fdaa84-d1a1-4556-b7c0-a233e6325253)
