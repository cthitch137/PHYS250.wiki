# Background
For this lab there were several terms that we need to be familiar with, first of which is an ordinary differential equation. An ODE is a differential equation where there is a single independent variable being solved for. Then according to its name, there is at least one function and a derivative(s) of that function. After figuring out the solution to the equation, we could make an approximation using the Taylor Expansion. This allows you to make a very close guess as to what the answer is using a Riemann Sum, of which also uses the functions derivatives. Not only that, but we used Euler's Method, another way of utilizing the functions derivatives. This uses a linear approximation to calculate short tangent distances to solve an initial value problem.

## Application of Methods
In this lab, we were trying to find the radioactive decay of nuclei from Uranium 235. To do this we could solve analytically, or apply Euler's method. The reason why we did this, is because the amount of remaining nuclei changes over a period of time. This results in a rapidly changing slope that can be observed the longer you record data on the nuclei. Below is the equation used to describe the amount of nuclei leftover as time goes on.

$$\frac{dN}{dt} = - \frac{N}{\tau}$$

However, this equation isn't enough on its own to plot the data on how many nuclei would be left over some amount of time. To do that we can follow the steps below showing how we can transform this differential equation into a standard equation to acquire an analytical solution. 

1. Separate variables by swapping the $N$ and $dt$ to opposite sides
$$\frac{dN}{N} = - \frac{dt}{\tau}$$
2. Integrate over both sides
$$\int_{N_0}^N \frac{dN}{N} = - \int_0^t \frac{dt}{\tau}$$
$$ln(N/N_0) = -\frac{1}{\tau} t$$
3. Raise each side to the exponential
$$e^{ln(N/N_0)} = e^{-\frac{1}{\tau} t}$$
$$N/N_0 = e^{-\frac{t}{\tau}}$$
4. This gives the analytic solution to how the number of nuclei changes with time:
$$N(t) = N_0 e^{-\frac{t}{\tau}}$$

Though if we wanted to apply Euler's method we can use the following steps:
$$N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t$$

We can then substitute $\frac{dN}{dt} = - \frac{N}{\tau}$ to get

$$N(t + Δt) ≈ N(t) - \frac{N}{\tau} \Delta t$$

Now with this equation we can see the number of Nuclei we have left after some period of time given some starting number of them.

# Application in Code
## Initialize
Now if we turn that equation into code, we can calculate the number of nuclei leftover using any input variables we desire.

To do this, we broke the whole idea into two functions. The first function was to use input data to output two arrays. The input data consisted of the initial number of nuclei (N0), the half-life of the nuclei (tau), how long to calculate N and time for (tmax), and the increment of time for more accurate results (dt). This function would then return two arrays. These two arrays are returned empty, one for time (t) and one for the number of nuclei (n_nuclei). These arrays are full of zeros and will be replaced with numbers within the next function. However the nuclei array has it's first element within the array set to the number of starting nuclei. This is import for the future calculations. Below is the code:

```python
def initialize(N0,tau,tmax,dt):
  '''
  Utilizes the ODE to calculate radioactive decay of a nuclei

  INPUT:
  N0 = initial number of nuclei
  tau = decay half-life of the nuclei
  tmax = how long to calculate N and time
  dt = the time step to use for advancing the system

  RETURNS:
  t = array of time (initially set to zeros) with the length of nsteps (tmax/dt)
  n_nuclei = array of number of nuclei (initially set to zeros) with the length of nsteps (tmax/dt)
  '''
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps,'f')
  n_nuclei = np.zeros(nsteps,'f')
  n_nuclei[0]=N0
  return t,n_nuclei
```

## Calculate

Now that we have our initialize function, we needed to calculate the input data. This function would take in the two arrays output from the last function, t and n_nuclei, as well as two of the same inputs from before, dt and tau. The point of this calculate function is to use the equation we found above to doe these calculations for us. The calculations then overwrite the zeros within the arrays that we made before and returns those same arrays. Now we can plot the data to see the radioactive decay over some period of time.

```python
def calculate(t,n_nuclei,dt,tau):
  '''
  Euler method used to approximate a number, in this case the numebr of surviving radioactive nuclei

  INPUTS:
  time array, t
  array containing the number of surviving nuclei at each time step, n_nuclei
  dt = the time step to use for advancing the system
  tau = decay half-life of the nuclei

  RETURNS:
  t = array of time with the length of nsteps (tmax/dt)
  n_nuclei = array of number of nuclei with the length of nsteps (tmax/dt)
  '''
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt

  return t,n_nuclei
```

# Plotting

Now with the two functions made, all that was left was to make a meaningful plot showcasing the data. Shown below are the initial inputs we used to replicate Uranium 235:

```python
N0 = 100 # number of nuclei (quantity)
tau = 1 # half life of each nuclei (seconds)
tmax = 5 # max time (seconds)
dt = 0.05 # time step
```

Along side this we can plot the analytic solution to act as a sort of line of best-fit. This way we can see if the data we plot from the functions are accurate compared to the data straight from an equation. Here is the code for the equation and the final graph:
```python
n_t = N0*(np.e**(-time/tau))
```

![image](https://github.com/cthitch137/PHYS250/assets/135170060/99f36a65-fdac-453d-9111-8205a1daa471)

In this graph, you will notice that there are other plots using different time steps. They are noticeably different from each other, more notably, different from the analytic solution. That being said, the Euler Method is just an approximation. This means that it can be more or less accurate depending one what it is you are trying to approximate. So, you can plot multiple of the same plot using the same data but with different time steps to see the difference in the approximations. From this you can see that by having more time steps you can easily increase the accuracy of Euler's Method. Simply having more points to plot will allow for a more accurate approximation mathematically and a stronger correlation visibly when plotted.

# Part 2: Cyclist with Air Resistance

## Background

Similarly to the first part, we used Euler's method to make approximations. However with this application, we compared two instances of velocity of a cyclist. That being said, this will involve forces acting upon an object. We know that Newton's laws play a large role in that exact application.

First we start with Newton's first law, the classic equation: $$F = ma$$ We can rearrange this equation and then solve Newton's second law for acceleration: $$a = \frac{F}{m}$$ $$\frac{dv}{dt} = \frac{F}{m}$$
If we change the derivatives to instead be differences we get: $$\frac{\Delta v}{\Delta t} = \frac{F}{m}$$
$$\frac{v_{i+1} - v_i}{\Delta t} = \frac{F}{m}$$
Finally, we can solve for $v_{i+1}$ which gives us: $$v_{i+1} = v_i + \frac{F}{m} \Delta t$$
This is the velocity equation we will use to calculate acceleration and velocity.

Its also important to note the difference between having air resistance and no air resistance is that they experience different forces. In the first instance, the cyclist is affected by the force of gravity and the normal force (equal amount) as any object does, except there is no air resistance. So when drawing the force diagram it ends up only having only the force of friction / push that propels the cyclist forward.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/6138adcf-e52f-428d-804b-9ffe027b9bb1)

Then we have the force diagram including air resistance, or the force of drag. This force works against the force of friction, hence adding a negative force. As learned in class, there are two kinds of drag that can affect an object, either linear (low velocities / tiny objects) or quadratic (normal velocities), which in this case it pertains to quadratic. This can be seen in the force diagram below.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/5f32a246-3ab1-4709-bf03-9a1f4a910a96)

Now using Euler's method, we can make approximations for values with and without air resistance. 

## Without Air Resistance

First before we get into the coding aspect we need to model the motion equation we want to use when ignoring air resistance. If we knew what the acceleration was, we could increment each step of time using the equation: $$v_{i+1} = v_i + a \Delta t $$

We also know that $F = ma$ which can be rearranged to be $a = \frac{F}{m}$. We can also express force using the power equation: $P = Fv$. These two equations can then be substituted into our velocity equation. $$v_{i+1} = v_i + a \Delta t $$ $$v_{i+1} = v_i + \frac{F}{m} \Delta t $$ $$v_{i+1} = v_i + \frac{P}{mv_i} \Delta t $$

### Acceleration

Our first step is to make a function for the acceleration. For this we can make it based off of the acceleration we found in or previous equation, $a = \frac{p}{mv}$. This means the function will have three inputs: Power output by the cyclist, P, the mass of the cyclist + the bicycle, m, and the velocity, v. Then the function will simply run through that equation and return the acceleration.
```python
def acceleration(P, m, v):
  """
  Calculates the acceleration of an object using the input power, mass and velocity
  
  INPUTS:
  P : output power of cyclist
  m : mass of cyclist and bicycle
  v : velocity

  RETURNS:
  a : acceleration
  """
  a = P / (m * v)
  return a
```
### Initialize
Now we need another initialize function that takes in initial velocity (v0), the total time (tmax), and the time steps (dt) to setup our arrays for time and velocity. This function will calculate the number of steps to go through, nsteps, using the total run time divided by the time steps, tmax/dt, then checking / setting nsteps to be an integer. Finally it sets up the arrays, t and v, although initially as zeros where the first element of velocity is an input v0.

```python
def initialize(v0, tmax, dt):
  """
  Calculates number of nsteps using tmax/dt
  Checks to see if nsteps is an integer
  Sets up arrays for velocity(v) and time(t) initially as zeros (first element of velocity is v0)

  INPUTS:
  v0   : initial velocity
  tmax : total time
  dt   : time steps

  RETURNS:
  t    : array of times (zeros)
  v    : array of velocities (zeros)
  """
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  v = np.zeros(nsteps)
  v[0] = v0

  return t,v
```
### Calculate
Moving on to the calculate function which will use Euler's method to approximate values for the time and velocity of the cyclist. To do so, the function must take in the time and velocity arrays, dt, as well as the power output (P) and the combined mass (m). The desired approximations are then returned in the t and v arrays. 
```python
def calculate(t, v, dt, P, m):
  """
  Calculates the values for the velocity and time arrays using the Euler method

  INPUTS:
  t : time array
  v : velocity array
  dt : time step
  P : power output of cyclist
  m : mass of cyclist

  RETURNS:
  t    : array of times 
  v    : array of velocities 
  """
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  
  return t,v
```
Now all that is left is to run the code with the initial given conditions:
* P = 400    (Watts)
* m = 70     (kg)
* v0 = 4     ($\frac{m}{s}$)
* dt = 0.1   (seconds)
* tmax = 200 (seconds)

The resulting plot can be seen below. As you can see, there is no exact limit to the velocity without air resistance. That being the case, the cyclist after about 200 seconds is just shy of 50 meters per second which is about 110 miles per hour. Not very realistic, but that's a given considering there's no air resistance.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/efcabbb7-3fac-4681-a62b-5e00fbd554c2)

## With Air Resistance
Adding air resistance means to add the force of drag. This equation can be expressed as $F_{drag} = -B_2 v^2$. In this equation we also need to define $B_2$ which stems from the fact we are using quadratic force of drag. $$B_2 = \frac{1}{2}C \rho A$$

### Acceleration
Now we have to make a new function that will calculate the acceleration but with the added air resistance. This changes the equation we had before from $$a = \frac{p}{mv}$$ to $$a = \frac{p}{mv} - \frac{B_2}{m} v^2$$

In this new equation, we have $C$ which is a constant, $\rho$ representing the density of air, and $A$ which is the cross-sectional area of the cyclist. Now making a new function around that equation can be seen below:
```python
def accel_resist(P, m, v, B2):
  """
  Calculates the acceleration of cyclist but with air resistances

  INPUTS:
  P  : power output of cyclist
  m  : mass
  v  : velocity
  B2 : coefficient of air resistance

  RETURNS:
  a : acceleration
  """
  a = (P/(m*v)) - (B2 / m) * v**2
  return a
```

### Calculation
Since we have to account for a new acceleration, that also means we need to make a new function to calculate the values. We can use the same initialize function since all that did was create the arrays and didn't rely on the air resistance. Overall the two calculation functions are the same, just with the added $B_2$ variable and the new acceleration function being added.

```python
def calculate_resist(t,v,dt,P,m,B2):
  """
  Calculates the values for the velocity and time arrays using the Euler method

  INPUTS:
  t : time array
  v : velocity array
  dt : time step
  P : power output of cyclist
  m : mass of cyclist
  B2 : coefficient of air resistance

  RETURNS:
  t    : array of times 
  v    : array of velocities 
  """
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t, v
```

### Plotting
All that is left is to define the initial conditions and plot both lines showing with and without air resistance.
* P = 400 (Watts)
* m = 70 (kg)
* v0 = 4 ($\frac{m}{s}$)
* dt = 0.1 (seconds)
* tmax = 200 (seconds)
* rho = 1.225 ($\frac{kg}{m^3}$)
* C = 0.5 (constant)
* A = 0.33 ($meters^2$)

It is important to note that $B_2$ needed to be calculated as was not done so in any of the functions since it practically acts as a constant. This was done recalling the equation from earlier, $B_2 = \frac{1}{2}C \rho A$, and used the initial conditions set above.

Now plotting both velocities we get this graph:

![image](https://github.com/cthitch137/PHYS250/assets/135170060/dd34fe4e-6746-468a-a0a1-15e12a2a6e15)

From this graph we can see that with air resistance, there is a limit to which a cyclist can achieve with these given conditions. So no matter how long or how much power the bicyclist puts in, there is a hard limit to their velocity. This is another application of Euler's method that allows for a comparison between sets of data. Despite it only being an approximation, we have already proven that by increasing the amount of steps taken, the more accurate the method becomes.

# Extra Function practice
## Equivalent Resistance in Parallel

Before we did the air resistance activity, we did some extra practice regarding functions. The goal of the first part was to make a function that would calculate the equivalent resistance of a circuit made in parallel. This function should be able to take in any size list of resistances and return that equivalent resistance.
```python
def req_parallel(resistors):
  resists = 0
  for i in range(len(resistors)):
    resists = resists + (1/resistors[i])
  Req = 1/resists
  return Req
```
Then according to the image below, we needed to define the given variables and calculate the current using the function we just made. This way we could better check whether or not the function works as intended and to give an application.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/acd670f1-8583-492a-ae53-8e16ad4295ca)

```python
R1 = 10000 #Ohms
R2 = 2000 #Ohms
R3 = 1000 #Ohms
volt = 9 #volts


Resistances = ([R1, R2, R3])
Req = req_parallel(Resistances)

Current = volt / Req

print(f'The current of the circuit above is {Current:.4f} amps.')
```
In this case, the output came out to be 0.0144 amps.

## Ethan's Challenge

Ethan also decided to give me an extra challenge in relation to the circuit activity. He wanted me design a function that would utilize Ohm's Law to output voltage, equivalent resistance, or current depending on what was input. This worked assuming the input variables were not in lists and the resistance that was input was an equivalent resistance, not a list of resistances either in series or parallel.

```python
def ohmslaw(voltage=None, res=None, I=None):
  if res and I:
    voltage = res * I
    return voltage
  if voltage and I:
    res = voltage / I
    return res
  if voltage and res:
    I = voltage / res
    return I
```
Then to check this / use this function, we used the following code:
```python
V = 10
R = 100
I = 2

print(ohmslaw(voltage=V,res=R))
print(ohmslaw(res=R,I=I))
print(ohmslaw(voltage=V,I=I))
```

The way this works is by assigning your conditions to the input within the function. It then goes through a series of $If$ statements to check which set of input variables it was given. This type of application can be useful because it makes the function more practical in the sense that it can be used in multiple ways. It doesn't just calculate voltage or just current, it does it all.