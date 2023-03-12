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


The first player seemed to be blocked by the first platform. I later discovered that there was a bug that prevented the player from jumping against the platform, instead of jumping "on" it. Also, the platforms were pretty random and didn't lead anywhere except that they were an obstruction. However, some players thought they could find things by climbing on the platforms and in the trees.

Because I meticulously placed monsters with hitboxes that were just a little bit larger than they are, the game made it seem like it was difficult to get past a monster, let alone a sequence of monsters with different levels of obstruction on the front plane. For example, at one point in the level, a tree on the front plane obstructs the player from seeing where the sprite is, which adds difficulty to jumping around the monster. Ultimately, I think I'll scale back and adjust the hitboxes as the game felt unnecessarily punishing. Nonetheless, I may have to resize the prefab monster a bit more to keep the game challenging.

Another difficulty with the game is the fact that the stage reloads whenever you hit a monster. This makes the game unforgiving and encourages the player to try again and again, to the point of frustration, but also satisfaction once the level is defeated. If the levels were longer, a system of lives (like 3) might be useful.

All players had the same behaviour: they tried again and again to the point of frustration and became more focused to a certain point where they started to make more mistakes and die on the first monsters.

Also, the atmosphere, assets, music and sprites were unanimously appreciated, which is inspired by Castlevania, but I didn't made them (wish I had).

As for the back shot mechanic, which allows you to hide in the bushes to escape the monsters, I had to tell the player sometimes towards the end of the playtest that they could hide in the bushes with jump+up. This surprised them and added a new dimension to their experience of the level, allowing them to avoid all the monsters and reach the mushroom at the end of the level. However, I need to put something in place to limit this mechanic, like a timer, a limited number of use or some other type of obstacle in the back.

So the difficulty was almost perfect, but the jumping bug and unforgivable hitboxes spoiled it a little bit, but not to the point of failure. 

As to the hypothesis the game was based on, I managed to find the front plane as an element of difficulty in itself and the back plane as a way to make the game easy. However, this ''easy'' mode should be very limited.

Playtest comments:
- AAaaaaaargh!!
- OMG, I'm trying! I really am!
- *clenches fist*
- Aaaaah! Pixel Art!
- OH nice! Both WASD and arrow keys. I personaly am an arrow type of guy.
- I'm stuck. (everyone)
- Controls are smooooth.
