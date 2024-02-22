# Background
For this lab, we needed to collect data for a mass oscillating on a spring. In other words, record data capturing simple harmonic motion. To do this, we set up a spring hanging from a metal stand and hooked a 100 g mass to the end of the spring as seen in the photo.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/972fbe22-93cd-4387-8ffb-51dc30416ddf)

Then to record the data, a vernier motion sensor tracked the motion of the spring oscillating and input that data into Vernier Graphical Analysis. Once we got data that presented reasonable results.

placeholder table for part 1
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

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

The last step before creating the analytical solution is to find $\omega$, or the radial velocity. This is done using the equation:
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