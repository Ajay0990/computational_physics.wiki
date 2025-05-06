# Goals
The goal of this lab is to explore what a fourier transform is. We will explore fourier transforms by looking at cosine waves and summing them together. We will also analyze sunspots versus time. Finally, we will explore audio signals and sounds and figure out information such as frequencies. 

# Overview
## summing cosine functions

Based on the general form of the cosine function: f(t) = Acos(wt+Φ). We can use different values of w (angular frequency), A (amplitude), and Φ (phase shift). For this, we used the frequencies: pi, 2*pi, and 4*pi. The different amplitudes were 0.5,1, and 0.75. The phase shifts were pi/2, pi, and 3pi/2. Using all of these values respectively, we plotted the functions which looked like this:
![image](https://github.com/user-attachments/assets/46f16858-609c-414a-87a0-ddb35c70bbc2)

Then, adding the functions together and graphing them, we get the graph: 
![image](https://github.com/user-attachments/assets/ebd8b3d9-076c-4165-9111-dd5646d7ec28).
 
Based on this graph, we can see how we are able to add different functions together, which is one of the fundamental properties of what the fourier transform is about. 

## Computing the fourier transform of the summed wave

To compute the fourier transform of our wave, we will make use of the numpy's fft functions. 

np.fft.rfft returns the amplitudes of fourier transform components. 

np.fft.rfftfreq calcuates the frequency arrays that correspond with the amplitudes. 

np.fft.irfft gives the inverse fourier transform which is useful when it comes to turning frequency back into data that is in terms of time. 


One exercise that was useful to see the amplitudes was to use np.fft and using np.fft.rfftfreq to be able to plot amplitude versus frequency. The plot for this looked like: 
![image](https://github.com/user-attachments/assets/0263fe36-ba01-4f4f-9251-49c9357e047f)

## Analyzing the Periodicity in Sunspots

For this part of the lab, we used data from a file that contained months and number of sunspots. This file was retrived using the !wget feature:
```python 
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```

After reading in the data from the file, the plot of sunspots versus months looked like:
![image](https://github.com/user-attachments/assets/292e6015-2e90-4b65-8311-8e0d05542379)

To analyze the periodicity of the number of sunspots, we used np.rfft to calculate the amplitude and did a process similar to earlier:
```python
Y = np.fft.rfft(nspots)

power = abs(Y)# the power

n= len(month)

dt = month[1]-month[0]

freq = np.fft.rfftfreq(n, d = dt)
period = (1/freq)/12

plt.figure()
plt.plot(period,power, 'bo', markersize = 5)
plt.plot(period,power)
plt.grid()
plt.xlabel("period")
plt.ylabel("power")
```
to get a graph of power vs period which looked like:

![image](https://github.com/user-attachments/assets/ab5d3130-d075-4a1d-8eba-907e0ae1d6a8)


## Building square waves from cosine functions:

To build the functions, we used this code:

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum = 0
t = np.linspace(0,4,100)
for i in range(1,100,2):
  # compute a new sine function
  fsin = a0/i*np.sin(i*w0*t)
  # plot the sine versus time
  plt.plot(t,fsin)
  # add the new function to the sum
  sum += fsin
# plot the sumwave vs time
plt.plot(t,sum)
plt.xlabel("sum")
plt.ylabel("time")
```
This ends up giving us this plot: 

![image](https://github.com/user-attachments/assets/9306258d-fb7a-46db-87a8-5f4eba583ef3)


As you can see, the square wave is plotted with a few other waves. The square wave is made by summing the other waves together. 

#  Analyzing Sound of Musical Instruments
For this part of the lab, we imported some sound from a turmpet and a piano. Plotting the sounds they look like:
![image](https://github.com/user-attachments/assets/c9f5c7e6-691c-4422-946c-6d755c375b81)
![image](https://github.com/user-attachments/assets/808de70e-ff0a-4e9c-b9c9-0f2f1c666201)

To analyze these frequencies, we had to use np.fft.rfft on both of the sounds. Then we calculated the time array by using this code:
```python
# calculate the time array
timearrp = np.arange(len(piano))/44100
timearrt = np.arange(len(trumpet))/44100
# calculate dt
dtp = timearrp[1] - timearrp[0]
dtt = timearrt[1] - timearrt[0]
# convert the output from rfft to a frequency spectrum
freqp = np.fft.rfftfreq(len(timearrp), d = dtp)
freqt = np.fft.rfftfreq(len(timearrt), d = dtt)


# plot power vs frequency for piano
plt.plot(freqp, Ppiano)
plt.title("Piano")
plt.ylabel("Period")
plt.xlabel("frequency")
plt.figure()
# plot power vs frequency for trumpet
plt.plot(freqt, Ptrumpet)
plt.title("trumpet")
plt.xlabel("frequency")
plt.ylabel("Period")
```

this gave us these two plots:
![image](https://github.com/user-attachments/assets/b0e89204-8bb1-409f-a53b-dc16b4cf4496)
![image](https://github.com/user-attachments/assets/e52285c0-126a-4f2e-bfa3-dbd562ff6c81)

Based on the frequency vs period, we can see that the two instruments were playing the same notes. However, the trumpet seems to output a larger range of frequencies while plying the note. 

