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
