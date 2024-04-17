# Overview
In this lab we will look at analyzing randomness in the first two dimensions. The concept modeled after the interaction of molecules in liquid and gas, resulting in random movement of the molecules. This type of motion is known as Brownian motion. First we will look at more basic functions that utilize random numbers and then move onto a more complex form.

# Random Numbers
The most basic function of randomness is a dice rolling function. We simply have a function with no inputs that chooses a random integer between 1 and 6. 

```python
def rolldie():
  """
  Generates a random number between 1 and 6

  INPUTS:
  NONE

  RETURNS:
  roll - number generated
  """
  roll = np.random.randint(low=1,high=7)

  return roll
```

Then looping over a list containing how many times we want the dice rolled, we can create a plot showing the numbers rolled and how many times they were rolled.

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/6b008b7c-9ff5-428d-96e2-18927238cd68" width=850 height=350>

From these graphs, you can see that the distribution tends to become more evenly distributed the more times you roll the die. That's not to say that you can't roll the die one thousand times and never roll a six, it's just unlikely for that to happen.

# Random Walk in One Dimension
The random walk is the main point of focus for this lab. To get started with it, we will configure it for one dimension. This will take into account the size of the step the person takes, and whether or not the direction they are travelling is positive or negative. To do this we will set an initial array of zeros, lets call this the position array. Then running through a loop from 1 to the number of desired steps, we will generate a random number between 0 and 1. If this number is less than 0.5, we will take the previous position and subtract a step size. Otherwise, we will add a step size. 

```python
def randomwalker(Nsteps=100, stepsize=1):
  """
  Makes a position array based on the number of steps for each step size

  INPUT:
  Nsteps - number of steps taken
  stepsize - step increments

  RETURN:
  pos - position array
  """
  pos = np.zeros(Nsteps)
  for i in range(1,Nsteps):
    rand = np.random.random()
    if rand < 0.5:
      pos[i] = pos[i-1] - stepsize
    else:
      pos[i] = pos[i-1] + stepsize


  return pos

pos = randomwalker()
plt.plot(pos)
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/e5446c4d-8372-4a17-ae67-7c61222f8221" width=450 height=350>

Just plotting the position value, we can see the path travelled by the walker. If we were to add another walker, we can see the randomness in effect by seeing how different their paths are.

```python
walker1 = randomwalker()
walker2 = randomwalker()

plt.plot(walker1,'bo',label='Walker 1')
plt.plot(walker2,'r^',label='Walker 2')
plt.xlabel('Number of Steps')
plt.ylabel('Walker Position')
plt.legend()
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/85d62633-c3bf-4747-a3ec-b8b737135f5c" width=450 height=350>

As you can see, both walkers take completely different paths, both of which start at the same point. Interestingly enough, they did actually cross paths again shortly after starting. <br>

Now if we were to calculate a mean distance of several walkers, we could create a best fit line to determine the slope of the walker's path. For this a total of 500 walkers were used to generate a strong mean. The position is gathered by looping from one to the desired number of walkers, calling the randomwalker function each time. Then the positions are added together and squared all into one variable. After looping thorough all of the walkers, the average is taken by dividing by the total number of walkers. The reason for the square is to prevent subtraction from occurring between each of the walkers positions. We want to find the average of each of the walker's paths, and so without the square, some of the paths may end up subtracting from each other due to negative values. <br>

```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum=np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  pos = randomwalker(Nsteps)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum += pos**2

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum/Nwalkers
```

Then if we create an array over the course of the total number of steps taken by each walker, we can create a best fit. This best fit will use that step array and the position average we just made. This can be done using ```np.polyfit``` This takes in an "x" value, in this case our step array, and a "y" value, the position average. However this alone will not make the best fit line. What we need to do now is use ```np.polyval``` which takes in the a slope and intercept and maps it to some array. For this case, that will be the result from the polyfit (result is [slope, y-intercept]) and the step array.

```python
step_array = np.arange(Nsteps)
plt.plot(xsq_ave,label="Walker Path Average")
plt.title(f'Average Walker Path of {Nwalkers} Walkers')
plt.xlabel('Walker Position')
plt.ylabel('Number of Steps')

# fit a polynomial to your data
c=np.polyfit(step_array, xsq_ave, 1)

# plot the best-fit polynomial with the data
bbest_fit = np.polyval(c,step_array)

plt.plot(step_array, bbest_fit,'k--',label=f"Best Fit: {c[0]:.4f}")

plt.legend()
```
<img src="https://github.com/cthitch137/PHYS250/assets/135170060/5203fe57-70bb-408c-a27e-029b99887fbf" width=450 height=350>

From this, we can see that the average path has a fairly linear relationship. The best fit line tells us that the slope is just under 1, that being a perfect linear relationship. This makes sense considering that some walkers may go further in the positive direction than other walkers which gets heavily weighted when squared. <br>

Now that we have the average for 500 walkers, we can see how strong of an impact step size has on the walker's path. To easily plot this, I made a list containing the desired step sizes to loop over. Once again defining the number of walkers, number of steps and making an array of steps as well. I looped over the list of step sizes for every step in that list, and proceeded to calculate the positions the same as before. I also performed the same calculations for the average all inside the initial loop.

```python
stepsizes = [2,3,4]
Nwalkers = 500
Nsteps = 100
steparray = np.arange(Nsteps)

plt.figure(figsize=(15,10))

ind = 1
for step in stepsizes:
  # create an array xsq_sum to store 100 values of the x^2
  xsq_sum=np.zeros(Nsteps)
  # create a loop to call your function 500 times (or Nwalkers times)
  for i in range(1,Nwalkers):
    pos = randomwalker(Nsteps,stepsize=step)
  # after each call, square the x values that are returned and add them to xsum
    xsq_sum += pos**2


  # once the loop is over, divide xsum by the number of walkers to get xsq_ave
  xsq_ave = xsq_sum/Nwalkers

  c=np.polyfit(steparray, xsq_ave, 1)
  best_fit = np.polyval(c,steparray)

  plt.subplot(2,3,ind)
  plt.title(f'Step size: {step}')
  plt.plot(steparray, best_fit, 'k--', label=f'Best Fit: {c[0]:.4f}')
  plt.plot(xsq_ave,label='Walker Path')
  plt.xlabel('Steps')
  plt.ylabel('Position Value')
  plt.legend()

# Sqrt mean
  xsq_ave2 = np.sqrt(xsq_ave)
  c=np.polyfit(steparray, xsq_ave2, 1)
  best_fit2 = np.polyval(c,steparray)

  plt.subplot(2,3,ind+3)
  plt.title(f'Root-Mean-Square Distance')
  plt.plot(steparray, best_fit2, 'k--', label=f'Best Fit: {c[0]:.4f}')
  plt.plot(xsq_ave2,label=f'Walker Path, step size: {step}')
  plt.xlabel('Steps')
  plt.ylabel('Position Value')

  plt.legend()
  ind+=1

  print(f"When the step size is {step}, the slope is {c[0]:.4f}")
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/3444953c-7679-4248-b384-8ea6dfa7f38f" width=850 height=450>

The top three graphs show the average path and the best fit line for that step size. Though they may not seem different visually, from the y-axis and the slope shown in the label, we can tell that the step size does make some difference. However, it does not change the type of relationship, just the numerical aspect in terms of size. <br>

The three bottom graphs show the average and the best fit, but this time the square-root of the average was taken. This is just to see how the root-mean-square distance scales with time. From this we see that the slope drastically decreases, though the same kind of relationship remains. Even as step size increases, not much of a difference is seen visually. However, we can see that in each case, the position trails off at around 80 steps.

# Random Walk in 2D
Now that the random walk is working in one dimension, we can apply what we know to make it two dimensional. Lets make a function that makes the path for a single path. The inputs can then just be the number of steps for the path, and the size of each step. Since we have two directions to work with, we can make two separate arrays, one for the x-direction and another for the y-direction. These arrays will initially be zeros and the number of steps long. We will loop over the arrays as we did previously. However, to make this more random, we will use sine and cosine for the path, rather than step size alone determining the path. To do this, we will generate a random number between zero and one, then multiply it by 2$\pi$, lets call this variable "direction". To generate the new position, we can take the previous position and add cos(direction) times the step size, for the x-position. For the y-position its the same process but instead using sine.

```python
def randomwalker2d(Nsteps=100,stepsize=1):
  xpos = np.zeros(Nsteps)
  ypos = np.zeros(Nsteps)

  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    x_temp = xpos[i-1] + stepsize*np.cos(direction)
    y_temp = ypos[i-1] + stepsize*np.sin(direction)

    xpos[i] = x_temp
    ypos[i] = y_temp
  return xpos, ypos
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/67e62ad2-d16a-45bb-9215-e9e744034220" width=450 height=350>

As you can see, this is far more chaotic than the one dimensional graph. I decided to model two walkers to show off the new randomness of this function. This is actually the ideal result considering this is the kind of motion we are trying to model. When it comes to modelling the path of particles, its likely to see something like this considering a particle's path can be easily influenced depending on the medium its travelling through. <br>

My original idea for modelling this was a bit different from this. Depending on the result of the random number generated, I would subtract the step size from the previous position, otherwise I would add the step size. This resulted is random motion, however it was not nearly as random or chaotic as using sine and cosine. 

```python
def old_randomwalker2d(Nsteps=100, stepsize=1):
  """
  Makes two position arrays based on the number of steps for each step size

  INPUT:
  Nsteps - number of steps taken
  stepsize - step increments

  RETURN:
  xpos - x position array
  ypos - y position array
  """
  xpos = np.zeros(Nsteps)
  ypos = np.zeros(Nsteps)

  for i in range(1,Nsteps):
    randx = np.random.random()

    if randx < 0.5:
      xpos[i] = xpos[i-1] - stepsize
    else:
      xpos[i] = xpos[i-1] + stepsize

    randy = np.random.random()
    if randy < 0.5:
      ypos[i] = ypos[i-1] - stepsize
    else:
      ypos[i] = ypos[i-1] + stepsize

  return xpos, ypos
```

Now that we have the random walk working in two directions, we can perform the same mean scaling to find the average slope. For this I made a function that takes in step size as a list to allow for multiple inputs at once. There are also inputs for the number of walkers and number of steps as integers. The overall process is the same as before except we are now computing the average for the x and y values. This changes the input into the polyfit function to use both the x and y average. The function then returns the output from polyfit and prints the slope for each step size.

```python
def rsq_scale2d(stepsizes=None, Nwalkers=100,Nsteps=100):
  """
  Performs r^2 scaling for a list of stepsizes, using some number of walkers, over some amount of steps

  INPUTS:
  stepsizes (list:any size, default = None [if None, auto set to 1]) - how large of a step that is taken
  Nwalkers (int, default = 100) - Number of walkers paths to be calculated
  Nsteps (int, default = 100) - How many steps are taken by each walker

  RETURNS:
  c_vals - contains slope and intercept
  """
  if stepsizes == None:
    stepsizes = [1]

  c_vals = []

  for step in stepsizes:
  # create an array xsq_sum to store 100 values of the x^2
    xsq_sum2d=np.zeros(Nsteps)
    ysq_sum2d=np.zeros(Nsteps)
  # create a loop to call your function 500 times (or Nwalkers times)
    for i in range(1,Nwalkers):
      xpos, ypos = randomwalker2d(stepsize=step)
  # after each call, square the x values that are returned and add them to xsum
      xsq_sum2d += xpos**2
      ysq_sum2d += ypos**2


  # once the loop is over, divide xsum by the number of walkers to get xsq_ave
    xsq_ave2d = xsq_sum2d/Nwalkers
    ysq_ave2d = ysq_sum2d/Nwalkers

    c2d = np.polyfit(xsq_ave2d, ysq_ave2d, 1)

    c_vals.append(c2d)

    print(f"When the step size is {step}, the slope is {c2d[0]:.4f}")

  return c_vals

stepsizes = [10,100,1000,10000]
c_vals=rsq_scale2d(stepsizes)
```

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/72e3dfb0-3b46-4aa0-b7be-5de8b8ca91b0" width=450 height=100>

What this tells us is the step size likely has some effect considering the slope increased alongside the step size. However, we see that the step size dropped after a step size of 10,000. This could be a result of the polyfit being the x and y position values rather than the step array like before. It could also have to do with the values being significantly more random than before.

# Brownian Motion
This finally brings us to Brownian Motion, or the motion of a particle in a gas. For this, we are actually use the same function as before with two dimensions. The difference is that we are going to confine the particle to a box. To do this we can add another input to the previous function that determines the length of the box containing the particle. With this input, we can make a while loop inside the for loop we already have.
```python
  for i in range(1, Nsteps):
    direction = np.random.random()*2*np.pi
    x_temp = xpos[i-1] + stepsize*np.cos(direction)
    y_temp = ypos[i-1] + stepsize*np.sin(direction)

    while (x_temp < 0) or (x_temp > length) or (y_temp < 0) or (y_temp > length):
      new_dir = np.random.random()*2*np.pi
      x_temp = xpos[i-1] + stepsize*np.cos(new_dir)
      y_temp = ypos[i-1] + stepsize*np.sin(new_dir)
```
This while loop will check if the particle goes outside the set bounds of the box. The reason why we use a while loop here is because we can have it run through new position values until it comes up with one within the set bounds. To better view the particle's path, it's initial position is set to be the center of the box.

```python
def Brownian(Nsteps=100, stepsize=1, length = 10):
  """
  Makes two position arrays based on the number of steps for each step size representing the path

  INPUT:
  Nsteps (int, default=100) - number of steps taken
  stepsize (int, default=1) - step increments
  length - (int, default=10) - size of the box

  RETURN:
  xpos - x position array
  ypos - y position array
  """
  xpos = np.zeros(Nsteps)
  ypos = np.zeros(Nsteps)

  xpos[0] = L/2
  ypos[0] = L/2

  for i in range(1, Nsteps):
    direction = np.random.random()*2*np.pi
    x_temp = xpos[i-1] + stepsize*np.cos(direction)
    y_temp = ypos[i-1] + stepsize*np.sin(direction)

    while (x_temp < 0) or (x_temp > length) or (y_temp < 0) or (y_temp > length):
      new_dir = np.random.random()*2*np.pi
      x_temp = xpos[i-1] + stepsize*np.cos(new_dir)
      y_temp = ypos[i-1] + stepsize*np.sin(new_dir)

    xpos[i] = x_temp
    ypos[i] = y_temp

  return xpos, ypos
```

Since all we changed were the bounds of the space the particle can occupy, there isn't much visible difference between this plot and the last one.

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/1f07cfbf-ec11-4b3a-b929-874585be693b" width=750 height=350>

Despite knowing that the particle will start at the center of the indicated box, I placed a marker to show where the origin of the particle is. It's useful when the path of the particle becomes more chaotic which can be seen when adding more steps. The graph below shows what happens when the amount of steps increases to 1000 steps.

<img src="https://github.com/cthitch137/PHYS250/assets/135170060/1976c76e-1dd8-44e6-b2a3-8a0f3977967b" width=750 height=350>

# Animating Brownian Motion
The last step is to now animate the motion of the particle to get a better idea of how the particle is moving within the box. Though we can see the path, along with where it started, it's still difficult to see where its going. This is especially true as we saw with the increased amount of steps. That being said, we can animate this motion by using certain imports.

```python
from matplotlib.animation import FuncAnimation
from matplotlib import rc
```

Effectively, this will allow us to run a function using two other functions. One will initialize the data to be empty lists (init), then another function to set the data to be certain values (animate). In this case the values being set are the random x and y values generated by the Brownian function. So it plots a point using the the ith interval its at. On top of that I added in the functionality to plot a line using every value up until that ith value.

```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = Brownian(length=L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)
line, = ax.plot([], [], 'b-', lw=3)
# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    line.set_data([], [])
    return point, line,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    point.set_data(xrand[i], yrand[i])
    line.set_data(xrand[:i], yrand[:i])
    return point, line,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()
```

Now that the code is all set, we can just call it using the code below.

```python
rc('animation', html='jshtml')
anim_walker
```

https://github.com/cthitch137/PHYS250/assets/135170060/3a105a89-f5b0-4968-b78f-f466a85a23c5


This animation shows how random a particle's path can be. There are some aspects that could further enhance this model. Those aspects could be adding the other specific particles that our modelled particle is interacting with. If that were accomplished, then we could add other mediums like different gases as they have different densities. Overall this kind of modelling is important to understand since interactions between particles is something that helps us understand more about nature. Specifically, it could help with fields dealing with diffusion. This could be to decrease the amount of time it takes for drink mixes diffuse into water. In other fields like disease modelling, it could be something like determining how fast a disease could spread in a given area. There is a wide range of applications that this type of motion can be used for which is why this lab is important.
