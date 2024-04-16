# Background
The goal of this lab was to model the simple harmonic motion of a planet orbiting a star. To do this we will utilize the Euler-Cromer method as to preserve conservation of energy within the orbits. For this lab we assumed the Sun's position to be fixed at the center with the Earth revolving around it. The position is of course in AU as opposed to meters and the time will be measured in years.

# Creating Functions

## Initialize
We will need a function that creates the initial sets of arrays with zeros. These arrays include position and velocity for x and y, and then the time. The function will have an inputs of initial x and y position and velocity for where the planet starts in its orbit and its velocity at that starting point. These arrays will be nsteps long which will be the total amount of time divided by the amount of steps in time that we want to take.

```python
def initialize (x0, y0, vx0, vy0, tmax, dt):
  """
  Sets up initial arrays of zeros for x and y position and velocity and time, also sets any initial values

  INPUTS:
  x0 - initial x position
  y0 - initial y position
  vx0 - initial x velocity
  vy0 - initial y velocity
  tmax - total time
  dt - time step

  RETURNS:
  time - time array
  x - x position array
  y - y position array
  vx - x velocity array
  vy - y velocity array
"""
  nsteps = int(tmax/dt)

  time = np.zeros(nsteps)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  vy = np.zeros(nsteps)

  x[0] = x0
  y[0] = y0
  vx[0] = vx0
  vy[0] = vy0

  return time, x, y, vx, vy
```

## Distance

Another function is needed to calculate the distance between the Earth and the Sun. This will be necessary when calculating the velocities in the calculate function. To do this we will simply use a form of the Pythagoras theorem to calculate a radius:

$$r = \sqrt{x^2 + y^2}$$

```python
def distance(x, y):
  """
  Calculates distance array using x and y array
  """
  r = np.sqrt(x**2 + y**2)
  return r
```

## Calculate

This function calculates the actual values for the velocity and time then the position with the Euler Method. For the velocity we will use the equation: 

$$v = v + \frac{4 \pi ^2 d}{r^3} \Delta t$$

However the velocity and position must be calculated separately so to account for that we use their respective terms:
 
$$v_x = v_x + \frac{4 \pi ^2 x}{r^3} \Delta t$$

$$and$$

$$v_y = v_y + \frac{4 \pi ^2 y}{r^3} \Delta t$$

We can add an optional argument for the cromer method to be used in scenarios we dont need to use it. This way we can calculate the position in two different ways.

```python
# write your calculate function
def calculate(time, x, y, vx, vy, dt, cromer=True):
  for i in range(1,len(time)):
    time[i] = time[i-1] + dt
    vx[i] = vx[i-1] + (((-4 * np.pi ** 2) / distance(x,y)**3)[i-1] * x[i-1]) * dt
    vy[i] = vy[i-1] + (((-4 * np.pi ** 2) / distance(x,y)**3)[i-1] * y[i-1]) * dt

    if cromer == True:
      x[i] = x[i-1] + vx[i] * dt
      y[i] = y[i-1] + vy[i] * dt
    else:
      x[i] = x[i-1] + vx[i-1] * dt
      y[i] = y[i-1] + vy[i-1] * dt
  return time, x, y,vx, vy
```

## Plotting Function

We can then make a function dedicated to plotting the arrays. This function will take in the calculated arrays as it's input and create subplots of the data. Specifically, the plots will be an orbital plot to show the eccentricity of the orbit, a position vs time, and a velocity vs time. This way any new data that is entered can be automatically plotted without having to replot new data myself. Since all this function will be doing is plotting, it wont need to return anything either.

```python
# write your make_plots function here
def make_plots(time, x, y, vx, vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel('Time (yr)')
  plt.ylabel('Position (au)')
  plt.legend()

  plt.subplot(1,3,2)
  plt.scatter(time, x, label='X Position')
  plt.scatter(time, y, label='Y Position')
  plt.scatter(time, distance(x,y), label='Radius')
  plt.xlabel('Time (yr)')
  plt.ylabel('Position (au)')
  plt.legend()

  plt.subplot(1,3,3)
  plt.scatter(time, vx, label='X Velocity')
  plt.scatter(time, vy, label='Y Velocity')
  plt.scatter(time, np.sqrt(vx**2 + vy**2), label='Total Velocity')
  plt.xlabel('Time (yr)')
  plt.ylabel(r'Velocity ($\frac{au}{yr}$)')
  plt.legend()
```

## Main Function
The point of this function is to simply call the other functions in order. So rather than having all of the functions called in one cell, it can be done in one line using a main function. For input, all it will need is the initial values, the max time, the time step and whether or not the optional cromer method will be used. In case we want to use this data for something else, we can have it return all of the calculated arrays too.

```python

  time, x, y, vx, vy = calculate(time, x, y, vx, vy, dt, cromer)

  make_plots(time, x, y, vx, vy)

  return time, x, y, vx, vy
```

# Plotting
Now that we have all of the functions in place, we just need to set the initial conditions and call the main function. For the conditions, we need to think about how the Earth's orbit works. If we were to view the orbit to be top down, and we implement an x-y coordinate plane, we could say at some point that Earth could be at the point (1,0). This is an easy place to start Earth's orbit. Now if the Earth were to start moving from this exact point, we can assume it wouldn't have any velocity in the x-direction since its at its right-most point in its orbit. Therefore by calculating velocity for the y-direction we can set that value as the initial y velocity, and 0 for the initial x-velocity. The equation we will use is

$$v_y = \frac{2\pi r}{T}$$

What this means is the velocity will be equal to 2 times pi times the radius, all divided by the period. We are assuming the orbit to have a radius of 1 au and the period to be 1 year. That puts the velocity at $2\pi \frac{au}{yr}$. 

With that we can set the initial conditions and call the main function.

```python
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2 * np.pi# initial y velocity in AU/yr
tmax = 1# time in years
dt = .01# time step in years


# call main
time, x, y, vx, vy = main(x0, y0, v0x, v0y, tmax, dt)
```

Now we can see the resulting graph:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/dc259a5f-69ba-4cca-9ef7-467bc1a95ce8)

From this we  can see that the radius is not necessarily affected by time. It remains constant throughout. You can see however that the velocity changes over time, though it changes at a regular rate. As in, the changes it goes through resembles that of sinusoidal waves, meaning it alternates at a predictable rate depending on where it's located within its orbit.

If we were to change that initial velocity, lets say by adding 1, that can cause a major shift. It not only changed its velocity at given points, but this also changes its position at a given time. Overall the radius was increased by almost 0.5 au.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/9e110263-bcc6-4020-bc5d-7eb113c52b3f)

Now if we decrease the initial velocity by 1, we will see the opposite effect. Now the total velocity that Earth reaches is close to 10, meanwhile the position from the sun drastically decreases depending on its position in its orbit. Overall the radius decreased by about 0.25 au.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/8b121439-1c35-4e7c-895b-931648b9f026)

We can now test the stability of the orbit by increasing the amount of time we go over from 1 year to  3 and 4 years.

### Three Years
![image](https://github.com/cthitch137/PHYS250/assets/135170060/6a7ae8d5-fc61-4448-8353-1aab9e36e7c5)

### Four Years
![image](https://github.com/cthitch137/PHYS250/assets/135170060/5d338a9e-337e-42ca-94d1-3330659196c5)

By looking at the orbital plot, we see there is no difference in the radius despite having it calculate 1 year versus 3 and 4 years worth of orbits.

However, if we now switch to using the standard Euler method, we can see what happens when we conserve energy. This can also serve as a test to see if the Euler-Cromer is calculating values properly relative to another method. This will be done by looking at three and four years worth of orbits. 

### Three Years
![image](https://github.com/cthitch137/PHYS250/assets/135170060/a37a75a0-8b33-4a75-a7bf-b646acc174ca)

### Four Years
![image](https://github.com/cthitch137/PHYS250/assets/135170060/faf91c89-fd27-4392-a14f-ea99748b84d0)

From both approximations, we can see the radius is constantly changing which is not true when it comes to planetary orbits. Since energy is no longer conserved, it causes the planet to not follow a standard orbit and causes the planet to stray further from the Sun while simultaneously getting closer. Therefore, the standard Euler method is likely not the best option for modeling planetary motion.

We can however model other planet's orbits. For this example I decided to model Neptune's orbit. This means there will be some change to the initial conditions. The initial x-position will become 30.06 au, and the period will be 164.8 years. This means the initial y-velocity will also change due to these other conditions. The same equation from before will be used.

```python
x0 =  30.06# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  (2 * np.pi * 30.06) / 164.8# initial y velocity in AU/yr
tmax = 164.8# time in years
dt = 1# time step in years


# call main
time, x, y, vx, vy = main(x0, y0, v0x, v0y, tmax, dt)
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/dfd1a992-0a16-450b-a8e5-b2e88a3a0f1b)

Here we can see that it follows the same pattern as when the Earth was modelled. However there are changes to the values seen on the axes, showing that there is a difference between the two planetary orbits.

Though these models are accurate for what they are trying to depict, they are not entirely accurate to the real motion. As there are many planets within the solar system, they all have some degree of gravitational pull on one another. This only models two bodies out of all eight planets. In a future assignment, this code will be altered to represent a three body motion where the Sun, Earth and Jupiter are calculated together.