Part of the requirements for my game is that it has instructions in-game. I think that it would improve the user experience if these instructions were shown when the user first plays the game, to step them through the basic actions that they can take.

I will implement the tutorial as a state machine. Each state has corresponding text that will be shown on the screen, and a condition that when it is satisfied switches to the next state. In the order that they appear, the states are:

* MoveRight - switch to Jump when X > 2
* Jump - switch to MoveLeft when Y < 6
* MoveLeft - switch to GoodJob when X < 0
* GoodJob
* Done - whenever X > 20