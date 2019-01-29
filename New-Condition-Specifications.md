Specifications for all new conditions on the web framework.

## Shape Estimation Condition
***DUE:*** February 4

***RESEARCHER/POINT PEOPLE:*** Madison & Tina

***IDENTIFIERS:***
* Base = Estimation
* Trial Type = Estimation
* Graph Type = Shapes
* Balancing = Random
* Condition Name = Shape Estimation

***SPECIFICATIONS:***

* Madison's [Doodle](https://imgur.com/a/a2Zx9T0)
* This task presents 2 shapes side by side. One shape is the reference shape, while the other is the modifiable shape, in which the user can increase or decrease the size of the shape (by pressing the M or Z keys). The goal is that the user will adjust the size of the modifiable shape so that it is as equal as possible to the reference shape's area. 
* Subconditions:
  * 3 types of shapes - circle, square, or triangle
    * So there are 3 x 3 = 9 different permutations of paired shapes (e.g. circle-circle, circle-square, circle-triangle etc.) 
  * 3 sizes that the reference shape can start on - 2cm, 4cm or 6 cm
  * 2 ways the modifiable shape can "start" on e.g. they can be either _smaller_ or _larger_ in size than the reference shape
    * For 2cm reference shape, low = 1.2, high = 3
    * For 4cm reference shape, low = 3.1, high = 5.3
    * For 6cm reference shape, low = 5.0, high = 6.5
  * **Total number of subconditions** = 9 [permutation of pairs] x 3 [possible reference sizes] x 2 [ways that modifiable shape can start] = 54
* Randomize the order of the 54 subconditions.
* On a given subcondition:
  * The reference and modifiable shape positions can be either left or right (randomized). So before a subcondition starts, there will be text like "Adjust the shape on the _left/right_ so that its size equals that of the other shape."
  * For a given subcondition, the user can make at most 4 adjustments **(!!! CHECK !!! - is it 4 rounds of 4 adjustments? So we have presentation of same subcondition 4 times, and the user can make 4 adjustments on EACH presentation of that subcondition?)**
  * The step size of the adjustment will be randomized (so not constant).
  * After the subject makes 4 inputs, it moves to the next subcondition.
