# Overview
In 1985, there was a devastating magnitude 8 earthquake that hit Mexico City. Despite being 300 kilometers away from the epicenter, the soil conditions caused the seismic waves to be even more destructive. Among all of the damage, buildings that were around 6 to 15 stories suffered the most damage, most collapsing. Meanwhile other buildings, both shorter and taller than that suffered damage, but didn't collapse. <br>

In this lab, we are going to go through the seismic wave data and analyze the dominant frequencies through Fourier transforms. With these frequencies, we can compare them to the natural frequencies of buildings to better understand as to why buildings with between 6 and 15 stories were specifically affected more than others.

# Reviewing Discrete Fourier Transforms
It's important to remember that functions such as y(t) are data sets within the time domain. This is data consisting of amplitude or intensity (power) as a function of time. This data contains some number of data points, N, over an even time step / interval, $\Delta t$. In order to determine the max frequency of the data set we can use the inverse of the time step, $f_{max} = \frac{1}{\Delta t}$. As for the Nyquist frequency, the highest measurable frequency, this will be half of the maximum frequency: $f_{Nyquist} = \frac{f_{max}}{2}$. Its possible that we will need to find the frequency step which we can get from dividing the maximum frequency by the total number of data points: $\Delta f = \frac{f_{max}}{N}$. <br>

As for the frequency spectrum itself, we can use the fft function within the numpy library. This will convert the data from the time domain, y(t), into the frequency domain, y(f), of which is length N. To achieve the Fourier spectrum, we will take the absolute value of the y(f) function as to only have the amplitudes. We will also be limiting the range to be from the lowest frequency, $\Delta f$ to the Nyquist frequency, $f_Nyquist$ as these values typically contain most of the data.

# Earthquakes from 1984 to 1986
We were given a csv datafile containing information on earthquakes with a magnitude greater than 2.5 that occurred between 1984 and 1986. To get the datafile, we simply used "!wget" and then the link to the file. To actually read the table we just used the astropy library and imported the table function. Below you can see an image of the output table.

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/aa36b8ca-5567-414a-b07f-279a67a3430c" width=1300 height=350>

For the purpose of this lab, we only used latitude, longitude, and magnitude (mag). To visualize this table, we can plot the latitude and longitude which should result in an image of the fault lines.

```python
equakes_lat = equakes['latitude']
equakes_long = equakes['longitude']

plt.figure(figsize=(10,8))

plt.scatter(equakes_long, equakes_lat, s=equakes['mag'])
plt.title('Earthquake Locations')
plt.xlabel('Longitude (degrees)')
plt.ylabel('Latitude (degrees)')
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/2124d1ed-098d-423e-b246-4ba5b9bd0f66" width=650 height=600>

There is a clear distribution of the earthquakes along the continental plates. Though it's still a little difficult trying to tell the size of these earthquakes. To do this we can make a histogram of the magnitudes.

```python
mybins =  np.arange(2,9,0.5)
plt.hist(equakes['mag'], bins = mybins)
plt.yscale('log')
plt.xlabel('Earthquake Magnitudes')
plt.ylabel('Number of Earthquakes')
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/77e2dc57-f608-483a-9232-3f44208375ed)

Due to the number of earthquakes, the y-axis was put into log scale to better fit the results. As you can see, the majority of earthquakes seem to be somewhere between magnitude 4 and 5. The earthquake that occurred in Mexico City during this time was a magnitude 8. An interesting question would be, how rare is this earthquake out of all of the earthquakes that have occurred during this time period? Well, over these two years, there were 19,685 earthquakes recorded total. Just counting those with a magnitude greater than 2.5, we can divide the number of earthquakes with a magnitude of 8 by the number of earthquakes that occurred.

```python
Eqmags = equakes['mag']
all_eq_mag = Eqmags > 2.5
mag_eight = Eqmags[all_eq_mag] == 8

fraction = len(Eqmags[all_eq_mag][mag_eight]) / len(Eqmags[all_eq_mag])
fraction*100 #percentage
```

Using the code above, I created a flag containing all of the earthquake magnitudes. Then I made a flag for just the earthquakes with a magnitude greater than 2.5. Using this list, I made a new variable for earthquakes whose magnitude was an 8. Taking the length of both of these lists and dividing them will result in a fraction of magnitude 8 earthquakes to overall earthquakes. Turning this into a percentage, I found it to be about 0.01% of all earthquakes that occurred.

# Analyzing the Seismic Waves
Now just working with the magnitude 8 earthquake that hit Mexico City, we can analyze the seismic waves. This data is from a seismograph that was located in Mexico City during the earthquake. This data file contains information about the magnitude, time of measurement, and the displacement, velocity, and acceleration of the wave. <br>

We can actually visualize the displacement, velocity and acceleration of the waves by simply plotting the amplitudes as a function of time.

```python
eq_accel = mex1985['accel']
eq_vel = mex1985['vel']
eq_displ = mex1985['displ']
eq_time = mex1985['time']

plt.figure(figsize = (12,14))

# Acceleration
plt.subplot(3,1,1)
plt.title('Acceleration vs Time')
plt.xlabel('Time (s)')
plt.ylabel(r'Accel $(\frac{cm}{s^2})$')
plt.plot(eq_time,eq_accel)

# Velocity
plt.subplot(3,1,2)
plt.title('Velocity vs Time')
plt.xlabel('Time (s)')
plt.ylabel(r'Velocity $(\frac{cm}{s})$')
plt.plot(eq_time,eq_vel)

# Displacement
plt.subplot(3,1,3)
plt.title('Displacement vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Displacement (cm)')
plt.plot(eq_time,eq_displ)
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/c7caef34-db72-4eb8-a0a7-a3bc6d3f7372" width=550 height=850>

From these plots, we can see that there are oscillations within the data, but its hard to pick out exactly what the period is. The most likely reason being that there are multiple different waves involved. To get a better idea of what happened, we can construct a frequency spectrum of the seismic waves. To do this, we can take the Fourier transform the acceleration, velocity, and displacement. 

```python
rYa = rfft(mex1985['accel'])
rYv = rfft(mex1985['vel'])
rYd = rfft(mex1985['displ'])

N = len(mex1985['time'])
dt = mex1985['time'][1]-mex1985['time'][0]
fmax = 1/dt

frequency = np.fft.rfftfreq(len(mex1985),d=1/fmax)
```

This code will allow us to convert the data from the time domain to the frequency domain. Furthermore, by taking the rfft, this will eliminate any imaginary values, resulting in just real frequencies.

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/3bd345c6-0051-4595-91f8-84d56ceaf78a" width=800 height=850>

On the left, you can see the real frequencies in its full range. However, that causes the data to not be as understandable. So on the right you will see the data ranging from 0 hertz to 2 hertz. Now you can see the strongest waves ranged from about 0.25 hertz to 0.6 hertz. The peak amplitude for acceleration, velocity and displacement all looming around the 0.5 hertz mark. This means that the seismic waves were the strongest at this frequency. We can actually find the period of time at which these peaks occurred. The way I went about this was by going through the acceleration amplitude values and picking out those greater than 10,000. This gives us the range of the highest values within this range due to the extreme peak and the immediate dip afterwards. Then dividing the 1 by the maximum frequency, then again with the minimum frequency, this gives us two times. These two times being a range of values, of which I found it to be between 1.51 seconds and 3.16 seconds.

# Construction Practice Recommendations
Now that we know the frequencies of the seismic waves, we can find out how many stories a building must have in order to have a similar natural frequency. During an earthquake, the seismic waves produced have a chance at having the same, or similar, frequency to that of an object, including buildings. When this happens, it causes the object to resonate, which is very bad for buildings as it can cause severe damage, at worst, collapse. Using the equation: $$f_0 = \frac{10}{N_{stories}}$$ we can rearrange it to be $$N_{stories} = \frac{10}{f_0}$$ This way we can use the highest amplitude frequency, which is the highest power frequency, and find what story building is affected the most. Using the peak of the acceleration value from the previous graph, I found the number of stories most susceptible to damage to be about 20 stories. That being said, buildings under, or above, are less likely to have significant damage done to them, such as collapsing. There are other methods of reinforcement that can be done as well to prevent a building from shaking as much during an earthquake that can also prevent collapse, one example being cross braces.

# Summary
From this lab, we learned how to take seismic data and find the frequencies at which it produced the most power. This type of information is useful when it comes to disaster prevention in the construction field. If you can determine where strong earthquakes typically occur and at what frequency it most commonly occurs at, then you can at least attempt to lessen the damage that could be caused. This is the exact reason why the earthquake that struck Mexico City is used as an example. It was found that a majority of the buildings that collapsed were between 6 and 15 stories tall. According to the calculation I made, the strongest wave produced would have the most adverse effect on 20 story buildings. However, there were also many other high peaks which explains as to why it was mostly 6 to 15 story buildings were affected as well. This is due to the frequencies caused by the earthquake to the similar, if not the same, as the natural frequencies of these buildings. This is known as resonance, causing the power of these waves to be amplified against these objects. By taking this data into account, we can better prepare buildings to be less susceptible to collapse during earthquakes, minimizing the damage. 