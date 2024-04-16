# Overview
This lab introduces the concept of Fourier transforms and how they are applied. The idea is that nearly all functions can be described as a summation of sine and cosine functions. The goal is to get an understanding of Fourier transforms through various application methods. This lab was broken into two parts, the first being the introduction and the second part moreso breaking it down and applying it.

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

From this graph we get that the piano's frequency peaks somewhere between 9-10 Watts at around 500 Hz which is close to a B just after middle C. There are other peaks occurring afterwards but are significantly smaller. As for the trumpet, we get peaks at 1.4 and 1.3 Watts, that being around 1000 Hz and 1600 Hz. That being said, the trumpet peaks at higher frequencies, but doesn't nearly put out as much power. These notes are likely the C above middle C for 1000 Hz, and for 1600 Hz, its likely a G two octaves up. All of these notes are within human hearing range which extends up to about 20 kHz.

# Part 2
## Coding Our Own FFT
Here we created our own version of the discrete Fourier transform. To do this, we created a function that returns the Fourier coefficients. These coefficients, put simply, are components of the input signal. With this, we know that we will need to input an array of amplitudes at discrete time intervals. Then in order to store the coefficients we calculate, we can setup a complex array of zeros that is the length of the number of data points, N / 2 + 1. Then looping over that same range, and again but over the range of the number of data points. This way we can loop over the input amplitudes while looping over time. To compute the coefficient, we can use the equation: $$Y_n = \sum\limits_{m=0}^{N-1} y_m e^{2\pi imn / N}$$
Below you can see the code used to make this calculation.
```python
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  N = len(y)

  c = np.zeros(N//2+1, complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m] * exp(-2j * pi * m * n/N)

  return c
```
Using the cosine waves from the first exercise in the first part of the lab, we can feed those amplitudes into the dft function and compare them with the numpy.rfft function (the difference between rfft and fft being that rfft is only real numbers and excludes imaginary values). 
<br>
Here is a graph showing the same cosine waves as before as a visualization.
![image](https://github.com/cthitch137/PHYS250/assets/135170060/62467ef0-f4ab-4c61-adf9-0dd4c3948cff)

By running these eamplitudes through both dft and fft functions, we get arrays as a result. In order to compare these more easily, we can make a plot of just these values and compare them to each other visually.

```python
plt.figure(figsize=(12,4))

plt.subplot(1,2,1)
plt.title("Frequency Spectrum of y using rfft")
plt.plot(rfft(y))

plt.subplot(1,2,2)
plt.title("Frequency Spectrum of y using dft")
plt.plot(dft(y))
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/66847a0e-f631-426f-b48c-38f30fe55c8a)

As you can see, these two graphs are identical, meaning, the dft function we made is returning the correct values. So why is this function important? When performing a discrete Fourier transformation, it allows the transformation to scale with the number of data points that are input. This makes it ideal for smaller sets of specific data like a digital signal as opposed to a normal Fourier transformation which is used for continuous signals. As previously stated, its more efficient the smaller the data set is when written this way as large datasets become very resource intensive. For this dataset, it takes the dft function 31.5 milliseconds from start to finish, compared to the fft function at 81.5 microseconds from start to finish.

## The Inverse Fourier Transform
This process inverses a Fourier transform, taking the signal from its frequency domain and converting it back to time domain. We can test this using the summed cosine wave from the previous exercise. 

```python
sumwave_fft = fft(sumwave)
sumwave_ifft = ifft(sumwave_fft)

plt.figure(figsize=(12,4))

plt.plot(t,sumwave, label="Original Sumwave")
plt.plot(t,sumwave_ifft,'ko',label="ifft of Sumwave")

plt.title('Amplitude versus Time (sec)')
plt.xlabel('Time (sec)')
plt.ylabel('Amplitude')
plt.legend()
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/b1f96ca6-d422-499e-be26-21313d2bc465)

As you can see, this graph shows the original summed cosine wave along with the ifft of that summed cosine wave. The results are the same showing that if you have a signal in a frequency domain, you can convert it to the time domain for the original signal. 

## Filtering Noise from an Audio Signal
Let's say we have an audio signal that has background noise in it. The resulting signal might look something like this.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/c72f2676-f77f-4d3e-aeff-3ccfed039196)

This resembles a cosine function but there is a noticeable interference in the signal. By making a function that filters the noise, we should get back a standard looking cosine wave. To do this, we need to do a Fourier transform on the input signal and find the frequencies. If we then set a max frequency for our signal and say that any frequency that is greater than or equal to that max is equal to zero in that transform, and invert the transform. In code, that looks like this:

```python
def filter_noise(y,t,fmax=10):
  # take the fft
  y_fft = rfft(y)
  n=len(t)
  TMAX = (t[1]-t[0])*(n-1)
  df = 1/TMAX # this is the lowest frequency we can sample

  frequency=np.arange(int(n/2)+1)*df
  # filter noise - any frequencies above fmax
  for i in range(len(frequency)):
    if frequency[i] >= fmax:
      y_fft[i] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(y_fft)
  # return results
  return yfiltered
```

Plotting the new filtered values over the input signal we can see if that solved our problem.

```python
yfiltered= filter_noise(sumwave, t)

plt.plot(t,sumwave, lw = 1)
plt.plot(t,yfiltered,lw=4, alpha=0.5)
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/c9a9d5ab-faf7-4777-bc97-98c932099b9e)

From this graph, we see that the new filtered wave is now a standard looking cosine wave as opposed to the cosine wave with the background noise. This is useful for something like sound mixing where certain peaks might sound unpleasant.

## Analyzing .wav Files
This exercise involves reading in sound files of instruments to then deconstruct the signal into its frequency spectrums. We can compare the amplitude of each instrument and the frequency at which they peak. Below are each of the instrument sound fiels we used. 
```python
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav
```
Just plotting the amplitude vs time of the Violin, we can see the amplitudes of the instrument within the sound file.
```python
N = len(signal)
T = 1/samplerate
t = N/samplerate # length of recording
t_array = np.arange(0,t,T)
plt.plot(t_array,signal)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/3af4c2f2-e07f-449c-aee2-cbb6b38fea3d)

Although this alone does not show us a lot of information. If we get the frequency spectrum then we can see at what frequency the instrument peaked in it's power. Here you can see an example as to how the value is calculated.
```python
############
## VIOLIN ##
############
sampleratev, signalv = wavfile.read('violinC4.wav')
Nv = len(signalv)
Tv = 1/sampleratev
tv = Nv/sampleratev # length of recording
tv_array = np.arange(0,tv,Tv)

YV = fft(signalv)
TMAXv = (Tv)*(Nv-1)
dfv = 1/TMAXv # this is the lowest frequency we can sample
vfrequency=np.arange(int(Nv/2)+1)*dfv
```
Performing the same calculations for the other three instruments, we can then visualize the amplitudes with their respective frequency spectrum.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/a809705d-4d5c-4591-910e-3bb7a9e41b0f)

From this we see that each instrument have different frequencies from each other. Not only are the frequencies different, but so are the values of the peaks. It's important to note that the values for the violin might appear to be small, but the scales on the y-axis is greater than that of the other three instruments. This indicates that the violin has the highest amplitudes, or the greatest power at that frequency than all the other instruments. This kind of analysis is important for something like audio mixing as the frequency range of all these instruments could be overpowering when played at the same time as others.
<br>
<br>
The last exercise was adding noise into an audio file. This was done by taking one of the sound files before, in this case the violin sound file and making a new signal by taking the Fourier transform of the violin signal. Then with that new signal, we can generate random integers based off of it and add it to the maximum amplitude.
```python
# Making a new signal
sampleratev, signalv = wavfile.read('violinC4.wav')
new = fft(signalv)

# Making noise
nnoise = 15000
randoms = np.random.randint(low=0,high=len(new),size=nnoise)
ampmax = 20000
amps = -ampmax + np.random.random(size=nnoise)*2*ampmax
Ynoise = new.copy()
Ynoise[randoms] = amps
newnoise = ifft(Ynoise)

# Playing the new signal with the original sample rate
Audio(data=newnoise, rate=sampleratev)
```

If we compare the sound of the original file to the file with the noise, it comes out slightly more fuzzy, depending on how much noise you add. Though, adding too much noise is possible as it starts to distort the audio. This type of application may not seem necessary but there are good reasons. This could be for simulation purposes and you need to add noise to make it as similar as possible. Sometimes it's not even about adding general noise, but altering the sound in some way to make it sound better.