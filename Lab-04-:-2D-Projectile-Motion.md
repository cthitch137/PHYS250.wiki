# Background
Using Euler's Method, we are going to model 2D projectile motion. This will use the same technique as used in Lab 3 where we incorporated air resistance. That means similar equations for the velocity and position will be used:

```python
x[i] = x[i-1] + vx[i-1]*dt
vx[i] = vx[i-1] + ax(input_parameters)*dt

y[i] = y[i-1] + vy[i-1]*dt
vy[i] = vy[i-1] + ay(input_parameters)*dt
```

However what will be different this time is seeing how the graph changes with different starting angles.

# Initial Values
There are several initial values that must be taken into account. For this lab we are modelling a cannonball being shot out on top of a cliff. This means we must set the initial mass and radius of the cannonball, the angle at which its fired, position, velocity and the time steps at which it will approximate at.

Since we will account for air resistance, we will nee the coefeccient of air resistance $B_2$. This is used in the equation $$F_{drag} = C \rho Av^2 = B_2 v^2$$ 
rearranging the equation we can solve for $B_2$. $$B_2 = C * \rho * A$$ This means we will have three other conditions to be given:
* C - Constant
* rho - density of air
* A - cross-sectional area of cannonball

```python
# enter the mass, radius of cannon ball
m =  15 # what is a good value for the mass of a cannon ball
r =  0.15 #radius of cannon ball in meters

# enter acceleration
g = 9.81

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# determine the initial x and y velocities
v0x = 15
v0y = 75

# enter time step dt
dt = .2

# calculate B2 here and save it as myB2
C = 0.5
rho = 1.225 # kg/m^3
A = np.pi * (r) ** 2
myB2 = C * rho * A
```

# Functions

## Acceleration

Now we also need to calculate the acceleration for the x and y direction separately.  Starting with the  vertical acceleration, we want the acceleration to change based on where the cannonball is in its flight. 

For the vertical acceleration, we need an input of velocity, mass, and $B_2$. This will detect if the current y-velocity is positive or negative and will change how it calculates the acceleration as a result.

```python
# write your function to calculate the vertical acceleration
def accel_y(vy, B2, m):
  g = 9.81
  if vy < 0:
    ay = -g + (B2 / m) * vy ** 2
  else:
    ay = -g - (B2 / m) * vy ** 2

  return ay

```

Then the same can be done for the horizontal acceleration and have it go based off of the x-velocity.

```python
def accel_x(vx, B2, m):
  if vx < 0:
    ax = (B2 / m) * vx ** 2
  else:
    ax = (-B2 / m) * vx ** 2
  return ax
```

## Calculate

To calculate the actual values, we will need lists that have the initial value as the first value. Then going through a loop the calculated values need to be appended to them. Rather than a 'for' loop, a 'while' loop will be used where it will keep looping for as long as the y position is greater than zero.

```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists
def calculate(x_0, y_0, v_0x, v_0y, dt, B2, m):
  vx = [v_0x]
  vy = [v_0y]
  x = [x_0]
  y = [y_0]
  t = [0]
  i = 1
  while y[i-1] >= 0:
    t.append(t[i-1] + dt)
    y.append(y[i-1] + vy[i-1]*dt)
    x.append(x[i-1] + vx[i-1]*dt)
    vy.append(vy[i-1] + accel_y(vy[i-1], B2, m) * dt)
    vx.append(vx[i-1] + accel_x(vx[i-1], B2, m) * dt)
    i+=1
  return t, x, y, vx, vy
```

Now plotting the resulting position and velocity versus time, we can see the effects of air resistance over time in a projectile motion graph.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/1f6a8361-2272-413d-89c5-9e78a0c5ef35)

We can see the gradual decrease in the velocity which results in a decrease in the amount of position gained over time. This is different from a basic projectile motion graph where air resistance is ignored as the line would be completely linear as opposed to curved. It is much more noticeable in the y-direction where the peak is not quite located in the middle of the projectile's flight, its offset slightly to the left. 

Another question is how the initial angle of the cannon firing the cannonball affects the flight path. I would expect the angle of 45 degrees above the horizontal to be the most efficient, as in having the most distance in the x-direction. 

```python
theta0_deg = np.arange(15,90,15)
v = 100
plt.figure(figsize=(8,8))
for i in range(len(theta0_deg)):
  theta = np.radians(theta0_deg)
  v0x = v * np.cos(theta[i])
  v0y = v * np.sin(theta[i])
  t1, x1, y1, vx1, vy1 = calculate(x0, y0, v0x, v0y, dt, myB2, m)
  plt.plot(x1,y1,label=f'$\Theta_0$ : {theta0_deg[i]}$\degree$')

plt.title('Position of Cannonball at Different Initial Angles')
plt.xlabel('Distance (m)')
plt.ylabel('Distance (m)')

plt.legend()
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/bb9b7a53-1446-4cfa-a0cf-c607836285f1)

Here we can see that 75 degrees resulted in the greatest height but the shortest distance, 45 degrees had middle of the road height and the furthest distance, and 15 degrees had the shortest height but middle of the road distance.

Overall we can conclude that air resistance has a strong affect on a projectile in motion. We can also determine that the angle at which the projectile is fired has a further affect as well.