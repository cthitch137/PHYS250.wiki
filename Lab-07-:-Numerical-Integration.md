# Background
There are many methods for implementing numerical integration into code. The most commonly known one being the rectangular method where the area of a rectangle is used to approximate the area of a function. By using smaller steps of the x-axis, we can then make the approximation more accurate. Specifically for this lab, we used trapezoidal integration which uses the same method of approximation but using the area of a trapezoid.

# Part 1 : Writing the Function
In order to implement the trapezoidal integration method, we will want to make a function that utilizes it. This way we can apply it across multiple scenarios without rewriting it every time. To do this we will need to describe the area of a trapezoid. This is done by this equation: 

$$A = \frac{base_1 + base_2}{2} h$$

However, if we orient the trapezoid such that there are two different y-values with the x-values being the same sized steps under a function, we can rewrite the equation as:

$$A = \frac{base_1 - base_2}{2}(height_1 + height_2)$$

Now to convert this to code, we want a function that uses the equation above and calculates the area based off of two arrays. An x array that goes from its smallest value and goes to its maximum value (follows the x-axis from left [negative] to right [positive]). Then we need the y array of y-values. What these values represent are values from a function with an input, x, and an output, y. Therefore we can input these arrays and find the area under that function. So we want to loop over each pair of values, using the current and previous value of x and y. In code:

```python
def trap(x,y):
  """
  Takes in arrays of x and y values

  INPUTS:
  x - array / list of x positions
  y - array / list of y positions

  RETURNS:
  A - list of  integral values of y between x values using trapezoidal method
  """
  A = 0
  for i in range(1, len(x)):
    A += 0.5 * (y[i-1] + y[i]) * (x[i] - x[i-1])
  return A
```

Here you can see we define a variable, A, in the function of which represents the area. As the loop goes through each pair of values, calculating the area of a trapezoid using the input x and y arrays, it adds that value to the A variable. This totals the area for the full range defined. This will be used after we have defined another function to find the value of y.

# Part 2 : Calculating the Area under the Half Circle

The general equation of a circle can be described as $r^2 = x^2 + y^2$ where r is the radius of the circle. This can be rearranged to find y values for an input radius, r.

$$y = \sqrt{r^2-x^2}$$

This equation can be easily turned into a function by simply turning the equation into code. If we pass in an array to the equation and have an argument that allows the radius to be changed, then the equation will automatically create an array of values for y, based off of x and the radius.

```python
def mycircle(x, r = 2):
  """
  Calculates y-values of a circle over a range of x-values

  INPUTS:
  x - array / list of x values
  r - radius of circle (optional arguement), default set to 2

  RETURNS:
  y - list of y-values
  """
  y = np.sqrt(r**2 - x**2)

  return y
```
With this function, we can have an array of x-values spanning some range of the x-axis and call the function above to calculate the y-values of a half-circle. Then we can call our trapezoid function to calculate the area through integration using the trapezoidal method.

If we wanted to determine the accuracy of this function, we can calculate the percent error:

$$\frac{known - calculated}{known} * 100$$

The known value in this case is found using the one half the equation for the area of a circle.

$$Area = \frac{1}{2} \pi r^2$$

Setting the radius to 2, and then using the above equation as the known value, we can see how accurate the two functions are if we set the x array to be ranged from -2 to 2 over 100 steps.

```python
x = np.linspace(-2,2,1000)
y = mycircle(x)

A = trap(x, y)
print(f"The area under the curve of the circle from -2 to 2 is {A:.5f}")

known = (0.5)*np.pi*2**2
perc_error = ((known - A) / known) * 100
print(perc_error)
```
From the function we get that the area is 6.27644 radians and a percent error of 0.1074%. Although a pretty close answer going by percent error, we can reduce it further if we increase the amount of steps taken on the x-axis. The reason this increases the accuracy is because this will increase the number of trapezoids used to approximate the area. The more trapezoids that are used, the more finite the number gets towards being exact.

For example if we were to increase the step size to be 1000 steps ranging from -2 to 2, the function calculates the area to be 6.28297 radians. This puts the percent error at 0.0034%.

# Part 3 : 
We can now apply the same idea from the last two parts to the Gaussian Function, or normal distribution.

$$f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2}$$

Once again, if we turn this into a function, we can simply pass in the terms, x, $\sigma$, and $\bar{x}$. $\sigma$ represents the standard deviation of the distribution which we can set default to one. Then $\bar{x}$ represents the mean, or average, of the distribution which can be set default to zero. Since we will be passing in an array of x-values, we wont need to loop over it and it will produce another array as a result.

```python
def mygauss(x, mean=0, sigma=1):
  """
  Calculates the Gaussian Function (normal distribution)

  INPUTS:
  x - values for x
  mean - average distribution
  sigma - standard deviation of the distribution

  RETURNS:
  fx - values calculated
  """

  fx = (1 / np.sqrt(2 * np.pi) * sigma) * np.exp(-0.5*( (x - mean) / sigma)**2)

  return fx
```

Now to integrate over this function, we can call the trapezoid function to approximate once again. As for the x-array, we can set the range as being from -1 to 1, -2 to 2 and / or -3 to 3 based on the graph below.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/71217689-3ff4-4d61-b51d-5f41dea73c46)
(Image from Normal Distribution wikipedia)

However, if we wish to calculate the percent error of our function, we will need to use the percent values shown as they represent the area for that portion of the function. In the instance of -3 to 3, we will need to total all of the percentages which will give us our known value. For this case the total percentage is 0.996. When calculated by the Gaussian function, we get that the area is about 0.9973... which gives an approximate percent error of 0.13%.

However, as seen from before, we can decrease this error by increasing the amount of steps we take on the x-axis.

# Part 4 : Using Built-In Python Functions
Utilizing an import from scipy.integrate, we can actually import trapezoid as a tactic to integrate over two arrays rather than using the function written in Part 1. This is useful for future projects as we wont have to rewrite the same function every time and can instead access it through one import. However, it's good to understand how a function operates to get a better understanding of how to use it.

If we revisit the half circle, using the imported trapezoid tactic, we end up getting and area of 6.27644 radians. This is the same value that we calculated with our own function. 

```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid as trapint
# set up x and y arrays for the half circle
x = np.linspace(-2, 2, 100)
y = mycircle(x)
# call scipy.integrate.trapezoid to perform the integration
integral = trapint(y, x)
# print your result and the expected answer in a formatted print statement
print(f"Trapezoid integral of a half circle (-2,2) = {integral:.5f}")
```

# Part 5 : Calculating Area Using Monte Carlo
The Monte Carlo method is one that uses random inputs to calculate an uncertain result. In this case we want to calculate the area of a half circle using two completely random arrays of x and y values. The idea is to plot these values and mark those under the function as being within the area of the half circle function and mark the rest as outside the function. Then we can calculate the area using those marked as being within the function divided by the total number of points times the area of a rectangle.

The way I went about doing this was by having two sets of random arrays. There is xrandom, ranging from -2 to 2 over 10,000 steps and yrandom, ranging from 0 to 2, also over 10,000 steps. Then setting up a x array of the same size, also ranging from -2 to 2 will allow us to plot the general function. Now to actually separate the points we want from the points outside the function, I went the route of making a flag for both cases. the keepFlag represents the points where the yrandom value is less than the calculated y-value from the mycircle function where xrandom was input. This results in the flag variable being a list of true and false values. If we sum the total amount of true values, we get the number of points we want to use for the area. Similarly, for the badFlag, we can set these as the points being greater than the calculated y-value. Once again we can sum this value to find the number of points outside the function. Then we calculate the area:

$$Area = \frac{N_good}{N_good + N_bad} * 8$$ (8 representing the area of a 4 x 2 rectangle)

Then as an input for the function, we can have a variable, visualize, and set the default to False. This will give us the ability to toggle the plotting on and off where the area is reported in the title and though its returned but the function. The points found within the function are plotted as blue circles, and those outside are red circles. Then the general function is represented as a black line.

```python
def mcintegrate(visualize=False):
  xrandom = np.random.uniform(low = -2, high = 2, size = 10000)
  yrandom = np.random.uniform(low = 0, high = 2, size = 10000)
  x = np.linspace(-2,2, 10000)
  func = mycircle(x)

  keepFlag = yrandom < mycircle(xrandom)
  Ngood = np.sum(keepFlag)

  badFlag = yrandom > mycircle(xrandom)
  Nbad = np.sum(badFlag)

  Area = Ngood / (Ngood + Nbad) * 8

  if visualize == True:
    plt.plot(xrandom[keepFlag], yrandom[keepFlag], 'bo', label='Good')
    plt.plot(xrandom[badFlag], yrandom[badFlag], 'ro', label='Bad')
    plt.plot(x,func, 'k-', linewidth=5, label='Function')
    plt.legend()

    plt.title(f'Monte Carlo Area = {Area}')
  else:
    None
  return Area
```

Setting visualize to True, we can see this plot:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/4cf3ab9a-8e38-4cdd-a9d4-e59b4766c220)

From this we can see that the inside of the function is blue and everything outside is red. This just outlines the area of the function as blue and everything else outside of the function as being red. This not only allows us to visualize the function, but we can see if the function we made is working properly. As there is no red within the area under the function, and no blue outside the function, we can determine that the function is working as intended.

