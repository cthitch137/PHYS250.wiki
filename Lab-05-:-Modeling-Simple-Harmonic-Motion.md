# Background
For this lab, we needed to collect data for a mass oscillating on a spring. In other words, record data capturing simple harmonic motion. To do this, we set up a spring hanging from a metal stand and hooked a 100 g mass to the end of the spring as seen in the photo.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/972fbe22-93cd-4387-8ffb-51dc30416ddf)

Then to record the data, a vernier motion sensor tracked the motion of the spring oscillating and input that data into Vernier Graphical Analysis. Once we got data that presented reasonable results, we exported it as a csv file to read it into a colab notebook.

Before getting into the lab itself, its important to know what variables we will be using and what they mean.

| Symbol  | Name | Units | Description |
| ------------- | ------------- | ------------- | ------------- |
| x | position | m | position of mass |
| A | amplitude | m | max displacement of mass |
| $\omega$ | angular frequency | $\frac{rad}{s}$ | oscillation rate |
| $\phi$ | phase constant | radians | initial offset angle |

We can relate all of these terms together using a general solution that describes the motion of a mass oscillating on a spring: $$x(t)=Acos(\omega t - \phi)$$

# Part 1:
Now that we have our data, we need to read it in to colab. Since we already have the file downloaded locally, we can simply upload the file using:

```
from google.colab import files
uploaded = files.upload()
for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
```

We can access the data by using `astropy.table` which allows us to access many kinds of file types as long as they are in a table-like format. In this case since it is saved as a csv, it will work. 

Now to visualize the data we can plot a position vs time graph.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/42b93d97-987a-484d-9cbe-b2c79bfc4414)

From this we can gather information such as the amplitude, A, and the period, T. These values are very important for our next step which is to create the analytical solution which should resemble the same position versus time graph. To find the amplitude, I simply found the max and min between times 0 and 1 as well as between 1 and 2. I then needed to subtract the minimum value from the maximum value which results in the amplitude. Then using those same max and min indices, I can use them on the time array that I have to get the times of the max and mins. By subtracting the time of the first peak from the time of the second peak, I can get the period. This gave me an amplitude of 0.165 meters and a period of 1.25 seconds.

The last step before creating the analytical solution is to find $\omega$, or the angular frequency. This is done using the equation:
$$\omega = \frac{2  \pi}{T}$$

Now that we have $\omega$ we can calculate the analytical solution which was done using this code:

```
def calc_SHO(A,omega,phi,t):
  x_t = A * np.cos(omega * t - phi)
  return x_t
```

By using $\phi = \frac{\pi}{4}$, we get this graph:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/73fe4b01-87d0-42a6-b4a0-9f9951b2a026)

From this we can see that the analytical solution is equal to that of the position vs time graph we made earlier. Therefore we can take the initial values for position = 0.065 m, velocity = 0.207 $\frac{m}{s}$, amplitude = 0.165 m, and the spring constant, k = 2.53 $\frac{N}{m}$. These initial values will be used in Part 2 of the lab.

# Part 2
Now that we have the analytical solution, we can use the Euler method to make an approximation and compare the results to the solution.

The first step is to make a function that calculates the acceleration. This function will use the spring constant, k, mass, m, and the displacement from equilibrium, dx. We can do this using Hooke's law which says that to extend or compress a spring by a certain distance, yhou will need to apply a force which scales at a linear rate with distance: $$F = -k*dx$$

We can set this equation equal to $F = ma$ and rearrange to solve for the acceleration, in which we get: $$a = \frac{-k*dx}{m}$$

Here is what it looks like in python:
```
def acceleration(k, m, dx):
  """
  Calculates the acceleration of a mass on the end of a spring according to Hooke's law.

  INPUT:
  k - spring constant
  m - mass
  dx - displacement from equilibrium

  RETURN:
  a - acceleration
  """
  a = -(k * dx) / m

  return a
```

As with the other Euler method labs, we must make the zero arrays which we will do with an initialize function. From this we need to make the amount of steps, nsteps, and set up the zero arrays for time, position and velocity at the length of nsteps. Then the initial values for position and velocity must also be set.

```
def initialize(x0, v0, tmax, dt):
  """
  Creates arrays of zeros for time, position and velocity that are nsteps long. Sets the initial values for position and velocity.

  INPUT:
  x0 - initial position
  v0 - initial velocity
  tmax - total time
  dt - time steps

  RETURN:
  time - zero array for time
  pos - zero array for position
  vel - zero array for velocity
  """

  nsteps = int(tmax/dt)

  time = np.zeros(nsteps)
  pos = np.zeros(nsteps)
  vel = np.zeros(nsteps)

  pos[0] = x0
  vel[0] = v0

  return time, pos, vel
```

All that is left is to make the function to calculate the values. As per usual it will calculate the current ith velocity and position using the previous value in the array and advances the time according to the time step given. This was done using a for loop as seen in the code below.

```
def calculate(time, pos, vel, k, m, dt, xeq=0):
  """
  Calculates the position and velocity as a function of time using the Euler Method.

  INPUT:
  time - zero array for time
  pos - zero array for position
  vel - zero array for velocity
  k - spring constant
  m - mass
  dt - time steps
  dx - displacement from equilibrium

  RETURN:
  time - zero array for time
  pos - zero array for position
  vel - zero array for velocity
  """

  for i in range(1, len(pos)):
    vel[i] = vel[i-1] + (acceleration(k, m, (xeq-pos[i-1])) * dt)
    pos[i] = pos[i-1] + (vel[i-1] * dt)
    time[i] = time[i-1] + dt


  return time, pos, vel
```

Before calling the functions, the initial conditions must be set. Those values are listed below as found in Part 1.
* x0 = 0.065
* vx0 = 0.207
* A = 0.165
* m = .1
* k = -2.53
* T = 1.25
* dt = T/100
* tmax = 5 * T

Then calling the functions, we can plot the position versus time and overplot the analytical solution for comparison.

```
# call initialize
time, pos, vel = initialize(x0, vx0, tmax, dt)

# call calculate
time, pos, vel = calculate(time, pos, vel, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time,pos, label='Position')

# overplot your analytic solution from Part 1
omega = (2 * np.pi) / T
phi = np.pi/4

def calc_SHO(A,omega,phi,t):
  x_t = A * np.cos(omega * t - phi)
  return x_t

plt.plot(time,calc_SHO(A,omega,phi,time), label=f'Analytic Solution : {phi:.2f} (radians)')

plt.xlabel('Time (s)')
plt.ylabel('Position (m)')
plt.title('Euler Method : Position (m) vs Time (s)')

plt.legend()
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/b080a28b-c1a2-497e-bb8e-0344e04653ab)

To get a better look at the result of the Euler method, we can make a plot showing the conservation of energy. The total mechanical energy of a mass oscillating on a spring can be described using $$E = KE + PE$$ 

$\therefore$

$$E = \frac{1}{2}mv_x^2 + \frac{1}{2}kx^2$$

By using this equation, we can make a plot of Energy vs Time which shows an increasing amount of energy over time. This tells us that the standard Euler method does not conserve energy. That being said, the Euler method may not be the best approach since it's not that accurate to what's actually happening. Instead we can use something called the Euler-Cromer method. This uses the same process as the standard Euler method. Except instead of using the previous velocity term to calculate the position, we will use the current velocity.

Now the calculate function looks like this:

```
def euler_cromer_calculate(time, pos, vel, k, m, dt, xeq=0):
  """
  Calculates the position and velocity as a function of time using the Euler-Cromer Method.

  INPUT:
  time - zero array for time
  pos - zero array for position
  vel - zero array for velocity
  k - spring constant
  m - mass
  dt - time steps
  dx - displacement from equilibrium

  RETURN:
  time - zero array for time
  pos - zero array for position
  vel - zero array for velocity
  """

  for i in range(0, len(pos)):
    vel[i] = vel[i-1] + (acceleration(k, m, (xeq-pos[i-1])) * dt)
    pos[i] = pos[i-1] + (vel[i] * dt)
    time[i] = time[i-1] + dt

  return time, pos, vel
```

Once again doing a position versus time plot, we now get a much different graph:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/c1d37258-a098-4871-8a31-c51fda8393c9)

By changing one variable from being the previous term to be the current term, we now have conservation of energy being accounted for. What happened is a change in up-to-date information. With the standard Euler method, the velocity and position are being calculated simultaneously which can lead to inaccuracies. So when we used the current velocity in the Euler-Cromer method, this allows for conservation of energy to be preserved, which leads to a more accurate representation. 