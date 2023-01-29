# Z Apocalypse: Testing by James Patrick Arellano & Rayan Syed

## Introduction
The aim of the game is for a character to survive in a zombie apocalypse. The main character is the person that is surviving in the environment. And the enemies are the zombies that are trying to eat the person. The character can be moved using the arrow keys in any direction in the environment. The game would end if the zombies collided with the character six times. However, the character can use the equipped weapon to kill the enemies (the gun can be aimed and shot using the mouse). By eliminating one zombie, the character earns 5 cash, and to upgrade the weapon, the character needs 400 cash (keep in mind that the character can only upgrade the weapon twice).In every level, the amount and the movement speed of the zombies increase.


##  Main Feature

The application has the following features:

- The environment
- Actors
- Health System
- Counters
- Gun Upgrade
- Print text if the player wins or loses

## Testing

### Environment 
![test1](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/Test1.jpg?raw=true)
### Scoreboard (score, cash, and level)
![test2](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test2.jpg?raw=true)
### Main Character
![test3](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test3.jpg?raw=true)
### Zombies
![test4](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test4.jpg?raw=true)
### Player's Health Bar
![test5](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test5.jpg?raw=true)
### Upgrade Button
![test6](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test6.jpg?raw=true)
### Gun Projectile (with upgrades)
![test7](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/Test7.jpg?raw=true)
### Print text "Win" or "Lose"
![test8.1](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test8.1.jpg?raw=true)
![test8.2](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/blob/main/Testing%20SS/test8.2.jpg?raw=true)


## Black Box Tests on Environment

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Environment | Myworld | display the game environment on screen| display the game environment on screen| ok

## Black Box Tests on Main Character

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Scoreboard | score | display score based on player's zombie kills on the top right of the screen | display score based on player's zombie kills on the top right of the screen   | ok
Scoreboard | cash| display cash accumulated every zombie kill on the top right of the screen  | display cash accumulated every zombie kill on the top right of the screen | ok
Scoreboard | level| display current level which changes every 60 seconds | display current level which changes every 60 seconds | ok

## Black Box Tests on Main Character

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Main Character | move up | The character moves north using the up arrow key | The character moves north using the up arrow key| ok
Main Character | move down | The character moves south using the down arrow key | The character moves south using the down arrow key | ok
Main Character | move left | The character moves west using the left arrow key | The character moves west using the left arrow key | ok
Main Character | move right | The character moves east using the right arrow key | The character moves east using the right arrow key | ok
Main Character | face up | The character faces north when the mouse cursor is dragged up | The character faces north when the mouse cursor is dragged up| ok
Main Character| face down | The character faces south when the mouse cursor is dragged down | The character faces south when the mouse cursor is dragged down  | ok
Main Character | face left| The character faces west when the mouse cursor is dragged left | The character faces west when the mouse cursor is dragged left | ok
Main Character| face right | The character faces east when the mouse cursor is dragged right | The character faces east when the mouse cursor is dragged right | ok

## Black Box Tests on Zombies

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Zombie | spawn | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again

## Black Box Tests on Player's health bar

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again

## Black Box Tests on Upgrade button

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again

## Black Box Tests on Gun projectile

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again

## Black Box Tests on Print text "Win" or "Lose"

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "0" | Error Message | Error Message | and try again