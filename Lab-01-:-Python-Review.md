# Goal
The overall goal of this lab was to develop or resharpen our python skills. This was done by solving various problems that required certain aspects of python programming to complete. Each aspect is an important concept such as utilizing functions and conditionals to accomplish specific tasks. This lab also touched on a written portion to learn how to write in latex to make organized equations.

# Overview
By using a given notebook, we had to test our python skills through multiple scenarios regarding conditionals and loops, functions, then finally plotting. Each aspect is used very often within python, and coding in general. By learning each of these and allow for a smooth experience while coding. If mastered, these skills can make other tasks easier whether its data management, calculations or proofs, etc. Especially in this class, it is important that these skills are understood at least at the basic level in order to succeed in future assignments.

## Conditionals and Loops
Here we had to determine whether or not two variables were equal or not in a couple of ways.
```
# Test whether or not 1/2 is the same as 1.0/2.0
x3 = 1/2
y3 = 1.0/2.0
if x3 == y3:
  `print(f'x1: {x3} and y1: {y3} are equal')
else:
  print(f'x1: {x3} and y1: {y3} are not equal')
```
Here we simply needed to determine if these two variables were equal in value. You can determine that they are equal as 1/2 is the same as 1.0/2.0 regardless of the number of zeros after the decimal place. However, since there are different types of data (that being floats, integers, etc), its important to know when code may or may not know if something is equal.

```
x = "00000000000000000000000000000000000000000000000000"

y = "00000000000000000000000000000000000000000000O00000"

if x == y:
  print('The lists are identical')
else:
  if len(x) == len(y):
    for i in range(len(x)):
      if x[i] == y[i]:
        continue
      else:
        print(f"There is a difference between x and y at character:{i}")
  else:
    print('You over complicated it.')
```
This is another way of using conditionals to find differences. Within this I also used a loop and a nested if statement. This code essentially combs through the two variables and determines if they are equal from the start. If they aren't the exact same, then it makes sure they are the same length. If the lengths are the same then it goes through the individual characters within the variables and finds which exact character is different from the other list. Both of these exercises are helpful as they use the same basis but are applied in different ways.

## Functions
Being able to make functions is very important as they can drastically reduce the amount of work necessary. Not only that but an optimized function can perform multiple tasks without being too taxing on a machine (task may take longer than it should to respond).
```
def feet2miles(feet=100):
  miles = feet/5280

  return miles

# This part is for testing the above.
m = feet2miles(5280)
print(m) # Should be 1
m = feet2miles(1)
print(m)
m = feet2miles(1000)
print(m)
```
This function simply does the conversion between feet and miles. Though basic, it still represents the ability to create a function that can either be called with a number of feet or even standalone with the default feet = 100 value.

# Important Figures
## Position / Velocity / Acceleration Graphs
Shown below are some figures representing position, velocity and acceleration, each of which relate to each other.
![image](https://github.com/cthitch137/PHYS250/assets/135170060/7839e5b3-f16a-41c3-b906-71d82963dca6)

These graphs show the relationship between each of the values. How going from position to velocity the graph changes from a parabola to a linearly decreasing line. Then going from velocity to acceleration, the relationship displayed changes again to a flat line at -9.8 as acceleration is constant. By creating graphs like these, it can clearly show relationships between different types of data that cant be seen as easily in something like a data table.

## Sin / Cos Graphs
These graphs represent sin and cos in radians.

![image](https://github.com/cthitch137/PHYS250/assets/135170060/c88e4607-7b62-469d-a962-9e2e72bd8556)

Again, being able to plot data is important because it can reveal relationships you may not have noticed while in a data table. It allows for a visual understanding as opposed to a mathematical understanding. However when plotting, it is important to properly label axes and titles of plots. Without them, it can be difficult for others to understand what is actually being plotted. Not only that but framing can be another big factor as there are many ways to frame data, with some ways being misleading.
