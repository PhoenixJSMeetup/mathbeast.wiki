Although not implemented as of v0.3, a score needs to be calculated for each game. The score will be based on the level of difficulty of the game and the number of questions answered.

The following are recommendations for implementing the business logic of the game:

Assuming that we have the following settings:
* **Upper limit:** The maximum value an operand can have.
* **Lower limit:** The minimum value an operand can have.
* **Number of questions:** How many questions need to be answered correctly to complete a stage.
* **Multiple Choices:** How many multiple choices should be displayed on each question.
* **Closeness:** How close to the right answer the wrong answers need to be. Percentage value.

### Rule 1:
The difficulty level increases as the upper limit, lower limit, number of questions, and multiples choices increase and the closeness decreases.


