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