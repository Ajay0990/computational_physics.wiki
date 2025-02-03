
# Goal:
The goal of this lab is to introduce the basic plotting and visualization functions that we will use throughout the semester. The main library used to do the plotting and visualization in this lab is matplotlib. 

# Overview:
# Read in data:
In this lab, we learned how to read in data 
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
```
# polar plot:
for this, we defined 200 r vales between 0 and 2 by using:
```python
r = np.linspace(0,2,200)
```

and we plotted using:
```python
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
# displaying an image 
I imported a file of an image by using:
```python
from google.colab import files
uploaded = files.upload()
```
and displayed it by using:
```python
image = image.imread("car.jpeg")
plt.imshow(image)
```

# Fitting a straight Line to Data:
To do this, I imported data from a datafile and used this code to graph and fit a line:
```python 
dat = np.loadtxt('millikan.txt.2') # gets the data from the link 
print(dat[:,0]) # this line and the next line is just to see the two columns. 
print(dat[:,1])
plt.scatter(dat[:,0],dat[:,1]) #plots the data
x = dat[:,0] #name the two columns as x and y
y= dat[:,1]
c = np.polyfit(x,y,1)
xmin = min(x) # gets x min and max
xmax = max(x)
xline = np.linspace(xmin,xmax,100) 
yline = np.polyval(c,xline)
plt.plot(xline,yline, color ='salmon') #plot xline and yline. 

print(f'h = {c[0]}')
print(f'phi = {c[1]}')
```

# Histograms:

We learned how to make histograms and add vertical lines at the average and lines at +- standard deviation. 

```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=1000000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

plt.axvline(color='pink')
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color = "gold", linestyle = "--")
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color = "gold", linestyle = "--")

```
The code produced this plot:
![image](https://github.com/user-attachments/assets/5079033c-96da-4932-b199-c117694f27a2)

# Multipanel Plot:
To make a multipanel plot, I used this code:
```python
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta))
plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))
plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))
plt.subplot(2,2,4)
plt.plot(theta,np.sin(theta))
plt.plot(theta,np.cos(theta))
plt.plot(theta,np.tan(theta))
```
![image](https://github.com/user-attachments/assets/3e3d9907-7cf1-4532-847b-f83689c09a5b)

# 3D plots:
We also saw how to do 3D plots which is interesting, the code for it was:
```python
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)
plt.title("A charged particle in a magnetic field")

```
which resulted in this plot:
![image](https://github.com/user-attachments/assets/dbf9465f-7811-48a1-b2bd-4e6382d2d309)
# bar graph:
For the plot of my choice, I followed a bar graph tutorial and made this plot:![image](https://github.com/user-attachments/assets/72559047-6fda-4df6-8685-68cea5cfeeee)

for reference, the code was:
```python
plt.style.use('_mpl-gallery')

# make data:
x = 0.5 + np.arange(8)
y = [4.8, 5.5, 3.5, 4.6, 6.5, 6.6, 2.6, 3.0]

# plot
fig, ax = plt.subplots()

ax.bar(x, y, width=1, edgecolor="white", linewidth=0.7)

ax.set(xlim=(0, 8), xticks=np.arange(1, 8),
       ylim=(0, 8), yticks=np.arange(1, 8))

plt.show()
```