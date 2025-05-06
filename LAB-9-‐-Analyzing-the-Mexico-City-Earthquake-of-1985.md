# Overview
In this lab, we will analyze the devastating earthquake earthquake that happened in Mexico City in 1985. We will analyze the earthquake and find out why the earthquake only collapsed buildings that were 6-15 stories high. Shorter and taller buildings did not collapse. 

## Importing data
To import the earthquake data, we did:
```python
# your code here to pull file with wget
from astropy.table import Table
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

# your code to read in the file
equakes = Table.read('earthquakes-1984-1986.csv')
equakes
```
This data generates this plot when you plot longitude and latitude:
![image](https://github.com/user-attachments/assets/18aa3526-5439-4999-922a-4f922feb3f84)

This plot shows us that earthquakes are more aligned to the tectonic plates of the Earth and that it does not randomly happen. 

From the same dataset, we plotted and found out that the fraction of earthquakes of magnitude 8 over earthquakes is 0.00010331645831180907.
This is a very small fraction of all the earthquakes that has happened. However, the Mexico City earthquake that are interested in is a magnitude 8 earthquake. 

## Analyzing the Seismic Waves

After importing the csv file of the data from the mexico earthquake, we plotted:
![image](https://github.com/user-attachments/assets/2b940709-b922-483d-baa1-1c643e05c78e)

running the data through:
```python
dt = table['time'][1]-table['time'][0]
N = len(table['time'])
freq = np.fft.rfftfreq(N, d=dt)

fftacc = abs(np.fft.rfft(table['accel']))
fftvel = abs(np.fft.rfft(table['vel']))
fftdispl = abs(np.fft.rfft(table['displ']))

plt.figure(figsize=(10,8))
plt.subplot(3,1,1)
plt.plot(freq,fftdispl)
plt.ylabel("displacement")
plt.subplot(3,1,2)
plt.plot(freq,fftvel)
plt.ylabel('velocity')
plt.subplot(3,1,3)
plt.plot(freq,fftacc)
plt.ylabel('acceleration')

plt.xlabel('frequencies')
```
We get the frequencies and plot against the acceleration, displacement, and velocity:

![image](https://github.com/user-attachments/assets/05250437-d02b-4a5c-b45c-04cdbf9969cf)

We can see that the frequencies have a spike in the same spot for all three. 

When looking where the amplitudes are large, we used this code to calculate:
```python
plt.figure(figsize=(10,8))
plt.subplot(3,1,1)
plt.plot(freq,fftdispl)
plt.ylabel("displacement")
plt.xlim(0,1)
plt.subplot(3,1,2)
plt.plot(freq,fftvel)
plt.ylabel('velocity')
plt.xlim(0,1)
plt.subplot(3,1,3)
plt.plot(freq,fftacc)
plt.ylabel('acceleration')
plt.xlim(0,1)
plt.xlabel('frequencies')
```
which gives us these graphs, which better shows the waves of the earthquake:
![image](https://github.com/user-attachments/assets/b7d0998f-bf5c-42d5-a41b-63448d901a3e)

## Recommending Changes in Construction Practices
Based on the analysis done above, we can conclude that buildings that have 20 stories will resonate.
The most important changes they can do so another earthquake would not be so devastating would be to make laws that prevent buildings from being made such that the buildings will not resonate with the earthquakes. Based on this data, they should put more stories or less than 20 stories so the building will not sit around the peak amplitude.