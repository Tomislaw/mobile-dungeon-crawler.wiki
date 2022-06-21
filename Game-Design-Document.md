# Ruins Raiders GDD

1. [Core concept](#1-core-concept)

2. [Game mechanics](#2-game-mechanics)
    1. [Core mechanics](#2i-core-mechanics)
    2. [Level design](#2ii-level-design)
    3. [Heroes](#2iii-heroes)
    4. [In game currency](#2iv-in-game-currency)

3. [Art & sound](#3-art--sound)
    1. [Art](#3i-art)
    2. [Sound](#3ii-sound)

## 1. Core concept
The main inspiration behind Ruins Raiders are games like [Celeste](https://store.steampowered.com/app/504230/Celeste/), [Broforce](https://store.steampowered.com/app/274190/Broforce/) or [Dead Cells](https://store.steampowered.com/app/588650/Dead_Cells/).

Despite being a lot of different action platformers being currently on the market, mobile platforms don't seems to be overpopulated by that genre.

Ruins Raiders aims to be 2d, pixel art action platformer for mobile devices. Port for PC is not excluded.

## 2. Game mechanics
### 2.i. Core mechanics


The game is characterized by these main mechanics:
1. Platformer, player need to traverse through different obstacles like pitfalls, spikes, moving and disapearring platforms, traps and other environmental dangers to reach the goal.
2. Combat elements, player needs to defeat enemies on its path or avoid them if possible. Also include boss fights.
3. Multiple levels with different theme. More of them being unlocked when player is progressing through the game.
4. The roster of heroes player can choose from to beat the level.
5. In game currency used for upgrading and unlocking heroes.

### 2.ii. Level design
The game will consists with multiple `campaigns`, which each of them will contain multiple `levels`, which will be also split into `sublevels`.

After failing `sublevel`, player will need to repeat whole `level` again.

There is possibility to introduce single use `respawn` mechanics for each level. User can watch additional ads to get additional chance to beat the `level` from the `sublevel` he failed to beat.

Failure is defined as player losing whole health before he can beat the `level`.

When hero is damaged by spikes or other environmental hazards, he will lose 1 heart and will be moved into beginning of the `sublevel`

When hero is damaged by enemy, he will lose 0.5 heart and won't be teleported anywhere. Stronger enemies like bosses might damage heroes more that by 0.5 heart per hit.

To avoid flustration, beating whole `level` should take from 1 to 5 minutes so player won't lose too much progression when he fail to beat a `level`.

Beating the `sublevel` should take from 10 seconds to 1 minute (boss fights might need longer time). That means somewhere about 4-10 `sublevels` per `level`.

`Campaigns` needs to be unlocked by clearing some condition (for example, beat 6 levels from the `campaign` A).

Player can find chests during exploring secret areas and at the end of each `level`. Chests will provide in game currency.

![levels](https://user-images.githubusercontent.com/29047748/174743493-421eba26-7b1b-4d6a-9b82-5baa7c782821.svg)

### 2.iii. Heroes
Player can choose different hero at the beginning of each level. 

Each hero will have unique special ability to distinguish them from the rest.

Each hero should have different pros and cons and be useful in different situations. 
For example, knight will have higher initial health pool and ability to deflect ranged projectiles using his sword.
Bowman will have higher mobility (speed and jumping height) and will take only half damage from environmental hazards.

New heroes should be unlockable with in game currency or some clear conditions (for example, beat Campaign A).

Player can use in game currency to upgrade his heroes. For example to increase health pool, damage dealt by attack, damage speed, mobility or power of special attack.

### 2.iv. In game currency
Player can earn in game currency by completing levels or finding secret chests or by just buying them using micro transactions.

Currency will be used for unlocking and upgrading heroes.

## 3. Art & sound
### 3.i. Art
Pixel art with limited color palette was chosen as main artistic design. Mostly for low effort needed to produce and maintain new art without making it looking ugly.

Color palette used is:

![levels](https://user-images.githubusercontent.com/29047748/174743366-27cc32e7-6f41-4a28-afe8-925873c50d22.svg)


Game is using modified tileset [from this source](https://adamatomic.itch.io/cavernas). Color palette and slight modification to tileset might be applied to add the game more unique feel.

Main game size is 260x160x pixels and limited by borders on each side when monitor is not having same resolution ratio as game window.

Main menu is not having any borders and should work any resolution ratio.

### 3.ii Sound
Ruins Raiders will use mostly chiptune music (or music with similar feel to chiptune) to match with the mood of the art style.


