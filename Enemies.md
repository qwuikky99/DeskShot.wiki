DeskShot features various different enemies and enemy states.

## Enemy States
### Enraging

Non-Speedy enemies have a 1 in 1000 chance every 0.1s to go Enraged if they have half of their base HP. Rage is indicated with a spinning 💢 at the corner of an enemy's sprite.

Rage gives an enemy:
- 1.5x speed
- 2x health they had when enraged (so, a Normal with 2 hp will have 4 hp after enraging)
- 2x damage

Some enemies have unique behaviours when enraged, such as Sneakies, who stop changing their visibility once enraged.


## Enemies
### Normal
![Animated Normal sprite.](https://github.com/qwuikky99/DeskShot/blob/main/wiki_assets/Normal_Anim.gif?raw=true)

Normal is the baseline to every enemy. A Normal appears as a black blob with an angry face.

|Property         |Value |
|-----------------|------|
| Speed           | 10   |
| Damage          | 3    |
| Health          | 3    |
| Score for kill  | 50   |
| Ability         | None |
| Special ability | None |

### Slow
![Animated Slow sprite.](https://github.com/qwuikky99/DeskShot/blob/main/wiki_assets/Slow_Anim.gif?raw=true)

Slows are a deviation from Normals, distinguished by their red appearance, squinted eyes and slower movement.

|Property         |Value                                      |
|-----------------|-------------------------------------------|
| Speed           | 6                                         |
| Damage          | 5                                         |
| Health          | 5                                         |
| Score for kill  | 75                                        |
| Ability         | Increased Health, Damage; Decreased Speed |
| Special ability | None                                      |

### Speedy
![Animated Speedy sprite.](https://github.com/qwuikky99/DeskShot/blob/main/wiki_assets/Speedy_Anim.gif?raw=true)

Speedies are the opposite to Slows, distinguished by their smaller sprite and hitbox, blue appearance, smile and faster movement.

|Property         |Value                                      |
|-----------------|-------------------------------------------|
| Speed           | 15                                        |
| Damage          | 1                                         |
| Health          | 1                                         |
| Score for kill  | 75                                        |
| Ability         | Increased Speed; Decreased Health, Damage |
| Special ability | None                                      |

### Sneaky
![Animated Sneaky sprite.](https://github.com/qwuikky99/DeskShot/blob/main/wiki_assets/Sneaky_Anim.gif?raw=true)

Sneakies are, as of writing this, the only blobs with a special ability. Distinguished by their green appearance, mischievous face and changing visibility.

|Property         |Value                                        |
|-----------------|---------------------------------------------|
| Speed           | 10                                          |
| Damage          | 3                                           |
| Health          | 5                                           |
| Score for kill  | 100                                         |
| Ability         | Increased Health                            |
| Special ability | When far from the Player, becomes invisible |