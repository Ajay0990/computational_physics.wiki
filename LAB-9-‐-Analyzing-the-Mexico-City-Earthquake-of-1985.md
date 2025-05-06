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
