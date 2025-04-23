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

To compute the fourier transform of our wave, we will make use of the numpy's fft functions. np.fft.rfft returns the amplitudes of fourier transform components. np.fft.rfftfreq calcuates the frequency arrays that correspond with the amplitudes. np.fft.irfft gives the inverse fourier transform which is useful when it comes to turning frequency back into data that is in terms of time. 


