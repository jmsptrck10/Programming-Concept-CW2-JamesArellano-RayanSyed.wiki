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
Environment | Myworld | Display the game environment on screen| Display the game environment on screen| ok

## Black Box Tests on Main Character

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Scoreboard | score | Display score based on player's zombie kills on the top right of the screen | Display score based on player's zombie kills on the top right of the screen | ok
Scoreboard | cash| Display cash accumulated every zombie kill on the top right of the screen  | Display cash accumulated every zombie kill on the top right of the screen | ok
Scoreboard | level| Display current level which changes every 60 seconds | Display current level which changes every 60 seconds | ok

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
Zombie | spawn | Generates zombies in the environment randomly | Generates zombies in the environment randomly | ok
Zombie | movemnt| The spawned zombies will move forwards to the main character | The spawned zombies will move forwards to the main character  | ok
Zombie | health | The zombies will die and disappear if collided with 2 projectiles | The zombies will die and disappear if collided with 2 projectiles | ok


## Black Box Tests on Player's health bar

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Player's health bar | health | The player will lose health and die if collided with a zombie six times | The player will lose health and die if collided with a zombie six times | ok

## Black Box Tests on Upgrade button

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Upgrade button | display | The upgrade button will display on the top right of the environment | The upgrade button will display on the top right of the environment | ok
Upgrade button | disappear | The upgrade button disappears after the second upgrade of the gun | The upgrade button disappears after the second upgrade of the gun | ok

## Black Box Tests on Gun projectile

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Gun projectile | Gun projectile | The main character shoots one bullet towards | The main character shoots one bullet towards | ok
Gun projectile | Gun projectile upgrade 1 | After the upgrade, the main character shoots two bullets towards | After the upgrade, the main character shoots two bullets towards | ok
Gun projectile | Gun projectile upgrade 2 | After the second upgrade, the main character shoots three bullets towards | After the second upgrade, the main character shoots three bullets towards  | ok


## Black Box Tests on Print text "Win" or "Lose"

Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Print text "Win" or "Lose" | Win | When the game is finished, "Congratulations, You Win!" text will print on the middle of the screen  | When the game is finished, "Congratulations, You Win!" text will print on the middle of the screen  | ok
Print text "Win" or "Lose" | Lose |  When the main character dies before the game is finished, "You Lose" + "the time that the player survives" text will print on the middle of the screen |  When the main character dies before the game is finished, "You Lose" + "the time that the player survives" text will print on the middle of the screen | ok
