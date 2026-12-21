# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```
import math


class cse:
    def mech(self, r):
        area = math.pi * (r ** 2)
        print(f"Area of the circle with radius {r} is: {area:.2f}")


radius = float(input("Enter the radius of the circle: "))
obj = cse()
obj.mech(radius)
```
## Output
```
Enter the radius of the circle: 7
Area of the circle with radius 7.0 is: 153.94
```
<img width="946" height="546" alt="image" src="https://github.com/user-attachments/assets/5a399a6f-8524-46f8-b25f-caf5bcc36df6" />

## Result
Thus, the Python program to calculate the area of a circle using class cse and method mech was executed successfully and the output was verified.
