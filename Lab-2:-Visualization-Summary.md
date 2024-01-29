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


