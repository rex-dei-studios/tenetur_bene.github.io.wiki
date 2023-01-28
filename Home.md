# Welcome to the tenetur_bene wiki
***
This is where I will be writing the documentation for a game
engine I have in developement, the name tenetur_bene is a
placeholder.
This engine is being created because the game engines I have
used have caused me great pain when it comes to the workflow
and as such this will be the main priority of tenetur_bene.
***
# code example and subsequent explanation
***
```
group entities {
  Thing Player(
    int x(0)
    int y(0)
  }
}
group physics {
  Thing ents(
    Thing instance entities.Player (
      #unlink {
        x
        y
      }
    ) Player
  )
  Thing Update (
    func void Player_update() {
      Thing reference physics.ents.Player(
        y(--physics:CONSTS:gravity)
      )
    }
  )
  :CONSTS:
    int gravity(-1)
  ;
}

:MAIN:
  loop forever(
    call physics.Update.Player_update();
    :STANDARD:display(physics.ents.Player.y);
  )
;
```
This code is pretty simple all it does is get create a 
player object create an instance of it, unlink that instance
from its parent and implement a function that decrements its
y by one and then display it.

you can see on line 1 we have `group entities` which is a
pattern you will see quite often in tenetur_bene. Groups
are containers that contain things and boxes. Groups are 
declared as `group <name> { <things and boxes> }` this
allows for easy identification of objects without
separating into multiple files. On line 2 we have `Thing 
Player(` this is declaring a thing named Player, a thing
is an object in tenetur_bene, they can hold parameters,
thing instances, thing references, and functions. Things
are declared as `Thing <name> (<parameters functions and
thing instances/references>)`. On line 3 you may notice we
have `int x(0)` this is defining a parameter, a parameter
is essentially just a variable `int x(0)` is equivalent to
c's `int x = 0;` parameters are declared as `<type> <name>
(<parameter>)`. The next new thing is on line 9, this being
`Thing instance entities.Player (` this defines a thing
instance, which is a copy of a thing that can be changed
separately from the original thing instances are declared
as so `Thing instance <object to instance> (<contents of
thing>) <name>`. On line 10 we will se `#unlink {` the #
denotes that 'unlink' is a flag, the unlink flag stops a
parameter from being set to the deault parameter of that
thing even if it is set to the last default parameter.
Flags can be written as so `#<flag name> {<parameters to be
affected>}`. On line 17 we see `func void Player_update() {`
which as you may have guessed is the declaration of a function.
functions are just reusable snippets of code. Functions are
declared as `func <type> <name>(<arguments>) {<code>}` On line
18 we see `Thing reference physics.ents.Player(` which defines
a thing reference, thing references are just references to a
thing, so that you can change the original thing. Thing
references are declared as `Thing reference <object to
reference>(<things to change>)`. On line 19 we use 
`y(--physics:CONSTS:gravity)` to decrement y by CONSTANT gravity
lets unpack this, `y(` refers to the y parameter of the Player
reference the `--` refers to decrementing by an argument
the `physics:CONSTS:gravity` refers to the CONSTANT gravity.
On line 23 we can see `:CONSTS:` a set of colons used to
enclose a name defines a box, boxes are special entry points
for the language, `:CONSTS:` is the box used for defining
constants for the current group and `:MAIN:` is the entry point
for the program. Box values can be defined as `:<box name>: <box 
values> ;`. On line 29 we have `loop forever(` loop is a keyword
that denotes a loop, it runs the code in the loop and then checks
whether or not the value passed into it is set to true (forever
is always true). Loops are declared as follows `loop <evaluation>
(<code>)`. The :STANDARD: box is the standard set of functions that
you can use. On line 30 we see the `call` keyword, call is just
used to call functions without a parameter to dump the output into.

Its c equivalent would be this:
```
//entities
typedef struct Player {
  int x;
  int y;
} Player;
//physics
const int gravity = 1;
void update_player(Player* player) {
  Player->y -= gravity;
}
Player player;
int main() {
  player.x = 0;
  player.y = 0;
  while(1) {
    update_player(&player);
    printf("%d\n", player.y);
  }
}
```