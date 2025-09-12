Project: clock-display
Authors: David Barnes and Michael Kölling

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling

It is discussed in chapter 3.

To use this project, create an instance of class ClockDisplay. Then inspect this 
instance and leave the object inspector window open. With the inspector window open, 
call the object's methods, such as timeTick and setTime. Watch the 
"displayString" in the inspector.

The displayString field simulates the actual clock display device. Were this 
program running in a real clock, it would change the real, physical display 
hardware instead of this string. The timeTick method would be triggered once 
every minute by some timer hardware.

Everything else could be pretty much the same.


Note: This project does not implement adequate handling of errors.


PART II
21. Because the constructor its initial values for hours and minutes to 24 and 60 respectively. These are the rollOverLimits, so as soon as the object is created, its values go back to 0.
23. I would need to call it 60 times. By calling the setTime method and changing the values to 01:00.
24. private NumberDisplay digit;
    digit = new NumberDisplay(10)

25. private Rectangle window;
    public Rectangle(int width, int length) 
{ 
          window = new Rectangle;
}

26. It creates 2 new NumberDisplay objects from the ClockDisplay object. Their time is defined by the parameters(int hour, int minute) once the object is created using this constructor.

27. They both have the two NumberDisplay objects with their limits in their assignments, but one has parameters while the other one doesn't. The first one has an updateDisplay method because its initial values are the rollOverLimits so they need to be updated as soon as the object is created. The second one doesn't have that requirement.

28. p1.print(filename, ...
    p1.getStatus(3)


29. 2 squares, a triangle and a circle.
30. roof.changeSize(60, 180);
    roof.moveHorizontal(20);
    roof.moveVertical(-60);
    roof.makeVisible();
31. No it doesn't.
32. 8%3 = 2.
33. The remainder is always positive, even if the equation has a negative number.
34. 0, 1, 2, 3, 4 and 5.
35. Any integer.
36. 
37.
