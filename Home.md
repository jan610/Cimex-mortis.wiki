#  CIMEX MORTIS
### Todo:
 [v] Have something playable within jam deadline

 [v] Creates branch for jam version. (New branch hosted by Janbo)

 [  ] Decide on a future path for the game

[ ] Clean up the code

 [  ] Get started

### Various general features and fixes:
[ ] green light under bot kasper: "forgot this one"

[ ] 1st person view ( would be fun to try)

[ ] X-box controllers

[ ] More sluggish and flowy underwater motion. Perhaps particles reacts to it.

## Questions:

What game genre?

Download or web game?

## Code structure

```
enemy-blob.agc
enemy-meanie.agc
game-init.agc
game-title.agc
game-menu.agc
game-debug.agc
player-movement.agc
player-attack.agc
player-death.agc
```
comments aplenty.

ZERO file names in the code, everything should be auto loaded using a media.txt, this will make it easier to switch out media(moddable) without haveing to recompile.  I already have a huge set of code to do this