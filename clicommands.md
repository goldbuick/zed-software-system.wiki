# description
some commands are only designed to be run from the terminal. they are primarily used to manage game state, add/edit codepages.

![](https://github.com/goldbuick/zed-software-system/blob/main/rez/page-list-terminal.png)

# features
#### `#help`
this will list some basic cli helper commands

#### `#books`
prints out all current books in memory.
also affords you to create a new book.

#### `#pages`
will list out the codepages of the currently running book.
the list is clickable hyperlinks that will open the code editor for the given codepage. 

#### `#trash`
creates a list of hyperlinks to delete books and/or pages out of memory.

#### `#save` ctrl/cmd+s
saves current state to the #url.

#### `#share`
creates clickable shortened #url to the current state.
will also print out a QR code that you can use to open the #url on your phone.

#### `#dev`
changes the engine clock such that loaders and cli commands still run. 
however any object board elements are not run. 
this is like starting the game in a paused state.
also the gadget inspector is enabled by default in dev mode.

#### `#fork` ctrl/cmd+f
instead of messing up your own state, use `#fork` to copy the current state into a new tab! fork, then try out your code to see if it works? then when you know the outcome, you can close the forked tab to discard the changes you made to the state.

#### `#restart`
sometimes it is useful to dump all the flags that are stored in a book. this is like reseting all the variables in the game. you will need to refresh the page after invoking `#restart`

#### `#nuke`
when the urge to start from a blank slate hits. 
use `#nuke` you get a short countdown, and then a page refresh with a blank #url.
I also like to use this to stop streaming as it does a page refresh.

#### `#gadget`
by default the gadget inspector is off. 
running `#gadget` will toggle the state on/off.
this is sort of like creative mode in minecraft.

#### `#joincode`
to share your running game with others request a `#joincode`.
this will create a clicktocopy join #url you can share with others to join your game.
we also display a QR code that people can use to join from their phones.



