# Overview
This lab introduces the concept of Fourier transforms and how they are applied. The idea is that nearly all functions can be described as a summation of sine and cosine functions. The goal is to get an understanding of what a transform through various methods. This lab was broken into two parts, the first being the introduction and the second part moreso breaking it down and applying it.

# Part 1
## Summing Cosine Functions
The cosine function can be described as $f(t) = Acos(\omega t + \phi)$.
<br>
<br>
To better visualize this, we graphed three different functions using times from 0 < t < 4 over 100 steps. These functions have an angular frequency of $\pi, 2\pi,$ and $4\pi$, amplitudes 0.5, 1.0, and 0.75, and phase shifted by $\frac{\pi}{2}, \pi,$ and $\frac{3\pi}{2}$, respectively. Also shown below is the code used to make the graphs:
```python
t = np.linspace(0,4,100)

omega = [np.pi, 2*np.pi, 4*np.pi]

A = [0.50, 1.00, 0.75]

phi = [np.pi/2, np.pi, 3*np.pi/2]

def function1(A, omega, t, phi):
  plt.figure(figsize=(12,16))
  sum_func = np.zeros(len(t))
  i=0
  for i in range(len(A)):
    func = A[i] * np.cos(omega[i]*t + phi[i])
    plt.subplot(4,1,i+1)
    if i == 0:
      plt.title('Summing Cosine Functions')
    plt.plot(t, func, label=f'Function {i+1}')
    sum_func+=func
    i=i+2
    plt.legend()
    plt.ylabel('Y-Values (radians)')
    plt.xlabel('Time (s)')
  plt.subplot(4,1,i)
  plt.plot(t, sum_func, label=f'Sum of Functions')
  plt.xlabel('Time (s)')
  plt.ylabel('Function Value (radians)')
  plt.legend()
  return sum_func
```
The function above uses the given values and inputs them into a cosine function to then plot. Those values are added into a sum_func to show the cosine values all in one signal. This represents the initial step before the transform can be done, essentially creating what would be an input signal.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/46078305-8569-44d2-aed8-14acb3517347)

As you can see, each of the three functions represent a cosine wave, but each are different since they used different values. When summed together, they create a new wave that does not look like any of the other functions. This is a fairly nice representation of an input signal one might see when collecting data, a jumble of other signals interwoven with each other.

## Computing the Fourier Transform of the Summed Wave
Now that we have our summed wave, we can now perform the Fourier transform using built in functions within the numpy library. So taking the Fourier transform of the summed wave, we can then convert the result into a more readable format such as power and frequency.
```python
# get the FFT of the summed wave
# save the output into the variable Y
Y = fft(sum_func)

#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# create a figure showing power versus frequency
plt.figure()
plt.title('Power vs Frequency')
plt.plot(frequency[0:-1], power)
# label the axes
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power (W)')
# add a grid using plt.grid()
plt.grid()
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/6423665f-efd0-44b6-98d5-3d46d902fddb)

As you can see from the graph, we have several peak. These peaks represent frequencies that output the highest power. So if for example the data were referencing an earthquake, if the waves produced by said earthquake may output the most power on a given object at those frequencies. In this case, the frequencies peak at around 0.25 Hz, 0.6 Hz, and 1.8 Hz. Considering that there were three distinct peaks on the summed wave, it makes sense to see that there are also three distinct peaks in terms of frequency here.

## Analyzing the Periodicity in Sunspots

Now using actual data on sunspots (from http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt) we can look at the number of sunspots and analyze them using a Fourier transform. This process is fairly similar to the summed wave from before. The main difference being that we are taking the transform of the number of sunspots and plotting it against time, in this case its recorded in months. Simply plotting the number of sunspots vs time, we see a somewhat stable cycle.

```python
data = np.loadtxt('sunspots.txt')
x = data[:,0]
y = data[:,1]

plt.plot(x,y)
plt.title('Number of Sunspots over Time (months)')
plt.xlabel('Time (months)')
plt.ylabel('Number of Sunpots')
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/3040988f-fa68-4b48-824b-7590e905d93c)

Now going through the transform, we can convert the output to be in the form of power. This time, rather than simply plotting the frequency and power again, we want to find the period. That being said, we can simple conversion, convert it to years for a smaller, more understandable graph.

```python
Y = fft(y)

n=len(x)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (x[1]-x[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# convert the frequency to period: period = 1/frequency
period = 1 / frequency[0:-1]

# plot the power versus period, rather than versus frequency
plt.figure()
plt.title('Sunspots : Power vs Period')
plt.plot(period/12, power, 'bo')
plt.xlim(0,20)
# label the axes
plt.xlabel('Period (Years)')
plt.ylabel('Power (W)')
# add a grid using plt.grid()
plt.grid()
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/128b226f-c6e3-4dee-8a0f-c2ea2384496c)

Now with this graph, we can see that initially, the power of the sunspots were relatively low compared to the ones about 10 years after. However, now the sunspots appear to be decreasing in power to where it was originally. Its possible that this is a typical cycle that the sun goes through, but it's limited by the amount of data we currently have. Going by the initial sunspots graph, I would have estimated that since there appears to be spikes every 100 months (~8 years) or so, that being the period. The only thing throwing me off is that there are some spikes with a lot of sunspots and others with very little. It's also more difficult considering that the x-axis is not very precise either, making the 100 months a rough estimate. However, we know the actual period for the number of sunspots to be about 11 years for our sun.

## Building a Square Wave from Sine Functions
When observing waves, it will almost always be representable in terms of a sine or cosine wave. To create a square wave, will sum together multiple different sine functions, the next wave being smaller in terms of amplitude and frequencies than the previous function. To do this, I created initial conditions of the period, amplitude and omega, then looped over the equation of the sine function. Then I used the index, i, to change the values being calculated. In total I ended up with 50 different sine functions.

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

t = np.linspace(0,4,250)
plt.figure(figsize=(12,8))
# try adding 50 sine functions together
sum_sinwave = np.zeros(len(t))
for i in range(1,100,2):
  # compute a new sine function
  y = a0/i * np.sin(i*t*w0)
  # plot the sine versus time
  plt.plot(t, y)
  # add the new function to the sum
  sum_sinwave += y
# plot the sumwave vs time
plt.plot(t, sum_sinwave, 'k-', label='Sumwave')
plt.legend()
plt.title('Square Wave from Sine Functions')
plt.xlabel('Times (s)')
plt.ylabel('Radians')
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/e2f78061-6351-4191-990b-9da9950239f9)

Here you can see all of the sine functions being plotted and the square wave as the result of the summation.

## Analyzing Sound of Musical Instruments
The last example involved using the sound generated by musical instruments. In this case a piano and trumpet were used. The data was simply read in from http://www-personal.umich.edu/~mejn/cp/data/piano.txt and http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt. Just plotting the values in these files, we get the frequency and the amount of samples.

```python
plt.figure(figsize=(12,10))
plt.subplot(2,1,1)
plt.title('Piano Waveform')
plt.plot(piano)
plt.xlabel('Samples')
plt.ylabel('Frequency')

plt.subplot(2,1,2)
plt.title('Trumpet Waveform')
plt.plot(trumpet)
plt.xlabel('Samples')
plt.ylabel('Frequency')
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/b2377b17-6751-4061-866f-306d9808cfd7)

Now with the Fourier transform, we can analyze the frequency spectrum. More simply put, this is a plot of power (Watts) vs frequency (Hz). This can be done similarly to the other sets of data except we want to set the max time to be the the number of samples we have divided by 44,100 as that is the industry standard for samples per second, or 44,100 Hz (44.1 kHz) at which music is recorded.

```python
Y_piano = fft(piano)
pn=len(piano)
ppower = abs(Y_piano)
pTMAX = (pn)/44100 # max time in sec
pdf = 1/pTMAX
pfreq=np.arange(int(pn/2))*pdf

Y_trumpet = fft(trumpet)
tn=len(trumpet)
tpower = abs(Y_trumpet)
tTMAX = (tn)/44100 # max time in sec
tdf = 1/tTMAX
tfreq=np.arange(int(tn/2))*tdf
```

When plotting this, it made the plot more clear when setting the limit on the x-axis to be from 0 to 5000 Hz as there were no significant spikes after that point.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/a7f08df9-5700-441a-9272-9c542be7e3ef)

From this graph we get that the piano's frequency peaks somewhere between 9-10 Watts at around 500 Hz which is close to a B just after middle C. There are other peaks occurring afterwards but are significantly smaller. As for the trumpet, we get peaks at 1.4 and 1.3 Watts, that being around 1000 Hz and 1600 Hz. That being said, the trumpet peaks at higher frequencies, but doesnt nearly put out as much power. These notes are likely the C above middle C for 1000 Hz, and for 1600 Hz, its likely a G two octaves up. All of these notes are within human hearing range which extends up to about 20 kHz.