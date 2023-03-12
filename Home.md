# CART 315
## PROTOTYPE 3

2023-03-09

Back from spring break (aka reading week).

For this prototype, I will be using the 2D platformer genre along with some death mechanics and animations, to make it somewhat interactive and dynamic. I found a library that has a castlevania feeling, which I will use along with music from XC3N, a local eletronic music artist (currently living in Shanghai).
[xc3n.bandcamp.com](https://t.co/XMtZsCCWzR)

## Gaming hypothesis

Can I make a game that uses mechanics with multiple layers of environment, such that the player can move from one plane to the other? If so, is it a viable way to construct puzzles by placing obstacles along the way?

The goal is to provide mechanics that might be useful when a task cannot be achieved on one plane, while another plane might prove useful. However, each plane has to have its constraint. 

### Before playtesting

Only the main level has the 'monster' constraint for now. Also, the instructions are unclear as to how you can switch plane, but the player should be able to see quite quickly since it's jump+up, which is often uncousciously done by players. 

### After playtesting

The first player seemed to be blocked by the first platform. I later found that there was a bug that prevented the player from jumping when jumping against the platform, instead of jumping 'on' it. Also, the platforms were pretty random and did not lead anywhere other than being somewhat of an obstacle. However, some players thought they could find things by going up in the platforms and in the trees.

However, since I meticulously placed monsters with hitboxes a tiny bit bigger than they are, the game felt like it's hard to get past one monster, let alone a sequence of monsters with different levels of obstruction. For example, at some point in the level, a tree on the front plane obstructs the player and cannot see where the sprite is located, which adds a difficulty to jump around the monster. Ultimately, I think I will reduce and adjust the hitboxes since the game felt unecessarily punishing. However, I might have to scale the prefab monster a bit more to keep the game challenging.

Another type of difficulty with the game is the fact that the scene is reloaded as soon as you hit a monster. This leads to an unforgiving game which hooks the player into trying again and again, to the point of frustration, but also with satisfaction once you beat the level. If the levels were longer, a system of lives (a tine amount like 3) might prove to be handy.

All players had the same reaction : they tried over and over to the point of frustration and they became more focused until some point where they would start to make more mistakes and die on the first monsters.

Also, the ambiance, assets, music and sprites were unanimously liked, which was inspired by Castlevania, but I did not make them (I wish I did).

As for the mechanic of the back plane, which hides you in the bush to evade monsters, I had to sometimes tell the player towards the end of the playtest that they could hide in the bush with jump + up. This lead to amazement and added a new dimension to their experience of the level, which allowed them to get past every monster and reach the mushroom at the end of the level. However, I need to implement something to limit this mechanic, like a timer or another type of obstacle.

So the difficulty was close to perfect, but the jump bug and the unforgiveable hitboxes ruined a bit the enjoyment, but not to the point of failure, since everyone still enjoyed repeating the level over and over.

Comments from the playtest : 
- AAaaaaaargh!!
- OMG, I'm trying! I really am!
- *clenches fist*
- Aaaaah! Pixel Art!
- OH nice! Both WASD and arrow keys. I personnaly am an arrow type of guy!
- I'm stuck (everyone)
- Controls are smooooth
