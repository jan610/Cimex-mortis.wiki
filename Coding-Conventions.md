## Code structure

```
enemy-blob.agc
enemy-meanie.agc
game-init.agc
game-title.agc
game-menu.agc
game-debug.agc
object-bullets.agc
player-movement.agc
player-attack.agc
player-death.agc
```

```
#include "includes/enemy-blob.agc"
enemy-blob()				// code which has to run right away
```

comments aplenty.

ZERO file names in the code, everything should be auto loaded using a media.txt, this will make it easier to switch out media(moddable) without haveing to recompile.  I already have a huge set of code to do this