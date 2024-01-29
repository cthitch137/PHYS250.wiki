# Important Points
## Conditionals
Conditionals can be made using the remainder of a value as seen in the code below. This could be useful just when sorting through data and you are trying to find specific values (doesnt have to just be even and odd numbers).
```
def oddeven(num):
  "Takes in an integer and returns whether or not the number is even or odd using an if/else statement"
  if num % 2 == 0:
    print('even steven')
  elif num % 2 == 1:
    print('thats odd')
  else:
    print('That wasnt an integer. Please try again')
```

## Reading in Data
There are many ways to load in data from an external source. This time it was in the form of a ".txt" file.
```
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]
```
In this code we loaded in the data through `np.loadtext()` and from there we could assign the specific columns of data to our own variables.
This is useful to organize data in a way that makes sense to you and can help you load in data in multiple ways. (also helped later on in the lab)

Also the resulting data came out like this:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/4c09ea91-ae13-4fbf-9948-716174ee7a6d)

![image](https://github.com/cthitch137/PHYS250/assets/135170060/96eeb946-808e-40de-8d70-ca2e8272bde6)

## Polar Plots
Sin and Cos are basic trigonometric functions that some are able to visualize pretty easily. However by plotting the functions this way allows for a new perspective.
```
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0,2,200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2*(np.pi)*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()

![image](https://github.com/cthitch137/PHYS250/assets/135170060/957aa2f7-a74d-4ef9-bd57-5b8d92a41118)

![image](https://github.com/cthitch137/PHYS250/assets/135170060/cdd5c375-ffc1-4652-b0af-45035671821d)
```

## Importing Images
This is important if you have an image on your computer or somewhere and want to display it in the notebook. One way of going about it is by uploading through `files.upload()` or you can use `!wget` and then a web address to download it. Then you can simply use:
```
iimage = image.imread("dwag.jpeg")
plt.imshow(iimage)
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/ed809e4f-ebc9-4d49-8e2e-75b12d1bd8bb)

This will display whatever image you input as long as the file is stored locally, otherwise a path will be needed before the image name.

## Best-fit lines

Another good skill is applying best-fine lines to show trends within data. Specifically for this lab we needed to find the value for Planck's constant and the work function according to the set of data given. All that needed to be done was splitting the dataset and creating a best fit using `np.polyfit`. From there you can create the best fit for x and y and plot those against each other for the line. Plotted alongside the data itself will show how close the best fit is. Show below is the code with the plot.

```
dataset = np.loadtxt('http://www-personal.umich.edu/~mejn/cp/data/millikan.txt')
# set the first column equal to temp in Kelvin
Hertz = dataset[:,0]

# set the second column equal to magnitude
Voltage = dataset[:,1]

c = np.polyfit(Hertz,Voltage,1) # Getting best fit values
xline = np.linspace(np.min(Hertz),np.max(Hertz),100) #making xline using min and max values according to Hertz values
yline = np.polyval(c,xline) # making corresponding yline using best fit values and xline

plt.plot(Hertz,Voltage,'k*')
plt.plot(xline,yline)
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/6f049298-5e20-498b-81ae-7b704fee2389)

## Histograms
These plots are useful for something like a survey or showing a number of something vs the desired representation/data. For example amount of people on y-axis and their test grades on the x-axis. Histograms offer a better representation of overall number of data points as opposed to using the standard `plt.plot`. 

```
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=10000)
plt.hist(gauss_values,100)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a vertical line at the average
# use plt.axvline()
plt.axvline(np.mean(gauss_values),linewidth=4, color='k')

# add code to plot dotted vertical lines at
# average + std
plt.axvline(np.mean(gauss_values) + np.std(gauss_values),linewidth=4, color='g', linestyle='--')
# average - std
plt.axvline(np.mean(gauss_values) - np.std(gauss_values),linewidth=4, color='g', linestyle='--')
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/59a92926-241f-427e-8bc7-ba30b1390c83)

## Subplots
Subplots are useful whenever you have multiple plots of one dataset that all relate to each other. For example if you have data about position, velocity and acceleration, subplots can be utilized to show them all next to each other to be easily viewed. It really offers itself as a better way to organize your plots. Sometimes they can be helpful when creating residual plots as well.
```
theta = np.linspace(0,2*np.pi,100)
plt.figure(figsize=(10,10))
# Sin
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta))
plt.title('sin(theta)')

# Cos
plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))
plt.title('cos(theta)')

# Tan
plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))
plt.title('tan(theta)')

# All
plt.subplot(2,2,4)
plt.plot(theta,np.sin(theta))
plt.plot(theta,np.cos(theta))
plt.plot(theta,np.tan(theta))
plt.title('Trig Functions')
plt.ylim(-1,1)
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/eb159447-edee-444a-aab8-c1bea1872b1f)

## 3D Plots
Sometimes a certain dataset can only be explained using a 3D plot, or more can be explained by viewing it in 3D.
```
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title('Coil Plot')
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/a68889c1-83ab-4406-ae8c-c199a9a40032)

Also, if you have the ability to rotate the plot around, then you can see more trends between more data points. An application that utilizes this kind of plotting is TOPCAT which can help with viewing astronomy datasets.

## Custom Plot
The last exercise was to make a plot of our own (or go onto matlab's website and replicate one).

I chose to do a plot of a frequency. It essentially mimics a frequency wave with "chirps" in it. These are essentially random blips within the frequency wave that can be viewed using the code below. Later they also added noise to more closely replicate a frequency wave, otherwise it would resemble a flat line. Then by utilizing subplots, they plotted the signal vs the "actual" frequency waves. This is to better show the data compared to what you would be receiving. From there, they simply plot the data and add titles to the axes.
```
np.random.seed()

dt = 0.0005
t = np.arange(0, 50, dt)
s1 = np.sin(2 * np.pi * 100 * t)
s2 = 2 * np.sin(2 * np.pi * 400 * t)
s3 = 1 * np.sin(2 * np.pi * 400 * t)
s4 = .5 * np.sin(2 * np.pi * 400 * t)

# create a transient "chirp"
s2[t <= 1] = s2[2 <= t] = 0

s3[t <= 5] = s2[8 <= t] = 0

s4[t <= 10.5] = s2[12.2 <= t] = 0


# add some noise into the mix
nse = .01 * np.random.random(size=len(t))

x = s1 + s2 + s3 + s4 + nse  # the signal
NFFT = 1024  # the length of the windowing segments
Fs = 1/dt  # the sampling frequency

fig, (ax1, ax2) = plt.subplots(nrows=2, sharex=True)
ax1.plot(t, x)
ax1.set_ylabel('Signal')

Pxx, freqs, bins, im = ax2.specgram(x, NFFT=NFFT, Fs=Fs)
# The `specgram` method returns 4 objects. They are:
# - Pxx: the periodogram
# - freqs: the frequency vector
# - bins: the centers of the time bins
# - im: the .image.AxesImage instance representing the data in the plot
ax2.set_xlabel('Time (s)')
ax2.set_ylabel('Frequency (Hz)')
ax2.set_xlim(0, 20)

plt.show()
```
![image](https://github.com/cthitch137/PHYS250/assets/135170060/24739eda-b318-4155-bf28-521435cdacb1)
