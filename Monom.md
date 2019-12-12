# Monom 

In mathematics, a monomial is, roughly speaking, a polynomial which has only one term. 

# List of functions:
Monom, get_coefficient, get_power, derivative, f, isZero, add, multipy, toString, equals, set_coefficient, set_power, getNewZeroMonom, initFromString, copy.


# Conditions for proper monom:
* The first letter could be a number or "x" or "-". 
* In case that "x" is not the first letter, Before "x", must be a number. 
* After "x", could nothing or "^". 
* After "^", must be a number. 
* The character "." could be only between numbers. 
* Brackets cannot be used.
* "x" cannot appear as power.
* To write only a number, cannot appear an number in the power.
*  In case that the user writes "X", the program will change it to "x".
*  The coefficient is a real number. 
*  The power  must be an Integer number. 
# Examples of an incorrect Monom: 
       1.     (3x)^2x      
       2.     2^3
       3.     2x^3.5
# Examples of an correct Monom: 
1.	3x^2
2.	8
3.	2.5x^3

**Function Name:** Add- Add between monomies
In case that the powers are equals, the function will work. Else, There is an error.
