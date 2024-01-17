Reviewing the basic python skills as a warmup.

[Python Intro](https://colab.research.google.com/drive/1nqStBQur00uAppO5ODkfp4vDAuWecLdM#scrollTo=LqxZCaQWIgCv)

Made this function that that demonstrates the skills learned
```python
def luckyseven(test_number):
  """ Check if the input number is 7 (input should be between 1 and 10) """
  #test_number = int(input("enter a number between 1 and 10\n"))

  # if number is greater than 10, then reject input
  if test_number > 10:
    print(f"I refuse to accept {test_number}, its a number greater than 10. Try again.")
    return 99

  # if number is less than 1, then reject input
  elif test_number < 1:
    print(f"I refuse to accept {test_number}, its a number less than 1. Try again.")
"""
    return -99

  # if the user enters 7, print "lucky guess"
  elif test_number == 7:
    print("Lucky Guess")
    return 1
  
  # for all other numbers, print "not correct - better luck next time!"
  else:
    print(f"{test_number} is not correct, try again.")
    return 0
```