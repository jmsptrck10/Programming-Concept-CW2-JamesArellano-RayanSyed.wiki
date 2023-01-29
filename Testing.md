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

### Environment display
![test1](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-1a50db670bcfd80934416b2835a7c6147a3016febf4336b6f02a9430ff4060c7)
### Scoreboard (score, cash, and level)
![test2](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-526262e44f1bc4bee2b742d5980b70ea30bb7bdbfee8c43d1edff0ae1b2678de)
### Main Character
![test3](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-d009f5ddaa81517e5f133ac4ada14f437184f730f2733f0e80edcf1670caab2f)
### Zombies
![test4](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-7f4ba0ce5eaecba62cd605ade0b647b02a92f2804005fe6479923303fba5c7f1)
### PLayer's Health Bar
![test5](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-8131639104c87ece58b521cb9724398c8c47a3bd916f9f7dd4f19be8dfa5e9e6)
### Upgrade Button
![test6](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-01ffa4968a705ddb1ebdcc19d9fe495808c86b84e3c5b8eed0e416101fd86ac8)
### Gun Projectile (with upgrades)
![test7](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-95b2fd5d5dea9a3fb09d9756563a8a4bfe44bdbf8ce6bd3415eda2e80cde8306)
### Print text "Win" or "Lose"
![test8.1](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-487349eba61309d8e747b9649bdf2f9b79756ae5fe1fd05a8dba9633e5775fdd)
![test8.2](https://github.com/jmsptrck10/Programming-Concept-CW2-JamesArellano-RayanSyed/commit/1f74998353e0d11bcd801c801269735009ae6faf#diff-3f639f09d5fc349a50752e845c747d52c5aeecce286a8e1e136894cc65dcb78f)


Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok