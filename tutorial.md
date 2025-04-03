# description
this is a starter tutorial on how to get a player moving around on the screen!

tl;dr link to a finished example https://bytes.zed.cafe/PrAQt4i8. 
this is for you to use as a working reference while you follow the tutorial.
by the end of the tutorial you should end up with a book like the finished example 👍🏻 

# sections
## starting screen
<img width="1293" alt="image" src="https://github.com/user-attachments/assets/26da0090-877e-4ebe-8527-e17a52cd636e" />

one of zed.cafe's shortcut keys is ctrl+s. you can save from anywhere and it will update the data in the `#hash` part of the url. try it now! ctrl+s.

<img width="649" alt="image" src="https://github.com/user-attachments/assets/f920926b-932f-44f9-be99-7ac5c28c3cfb" />

you should see a message like wrote X number of chars + an abbreviation of the data saved to the url. 

the url should now look more like => `https://zed.cafe/#UEsDBAoAAAAIAAAgIgHcACzI...` 

## terminology 
we have a handful of topics on zed.cafe that we use to describe how things are setup and work.

#### codepage
a codepage is one of the basic building blocks of zed.cafe. it is a simple container of code + game data.
what kind of game data is based on what the codepage describes.

#### book
a book is a collection of codepages, a human readable id, and persistent flags.
it holds both the code for and the state of the currently running software. 

#### zzt
ZZT is a 1991 action adventure puzzle video game and game creation system made by Tim Sweeney.
https://en.wikipedia.org/wiki/ZZT

#### zss
zss is zed.cafe's scripting language and is based on zzt-oop.

#### stat
stats are game element attributes. things like what color? what char? we have a standard set of built-in stats, but also support adding custom ones as well.

#### flag
flags are values held by players. things like health, ammo, etc..

#### words
we use words to describe values in zss, things like colors, directions, numbers and text.

#### commands
commands are used to make changes to the currently running software. things like changing board elements, sending a message, updating stats or flags.

#### message
we handle interactions between the game engine, and board elements through sending messages. when one board element bumps into another, we send a message as a response.

#### player
player board elements are how users pilot their way through the game. a player also carries with it a collection of flags like health, ammo, gems.

### using the terminal
todo: talk about how to open / close the terminal. what it means to run a cli `#command`.

### what is zss ?
zss is zed.cafe's scripting language and it is based off of zzt-oop.
for a very in depth reference for zzt-oop look here https://apocalyptech.com/games/zzt/manual/langref.html

### learning zss syntax
zss is based off of zzt-oop and extends the language with some quality of life improvements.

#### `@  stat`
#### `"  text`
#### `/? movement`
#### `#  command`
#### `:  label`
#### `'  comment`
#### `!  hyperlink`

### updating the boardview
in order to have a player moving around on the board we need at least two codepages.

<img width="1312" alt="image" src="https://github.com/user-attachments/assets/f3dbdf4d-6d35-447b-87e3-33b16eb04125" />
if you have closed the terminal, open the terminal by typing `?` and create two new codepages:

```
@player
```
```
@board test land
```

after creating a `@player` codepage and a `@board` codepage.
we need to tell zed.cafe **where** to start the player.
to do this update your board codepage to include a `@title` stat
open the terminal by typing `?` and use `#pages` to list codepages and update your board codepage to:

```
@board test land
@title
```

hit ctrl+s to save, and then ctrl+r to refresh the page.
you should see a single char, this is the default look for object elements.

<img width="1273" alt="image" src="https://github.com/user-attachments/assets/225bbd3d-6179-48b8-b994-8890aeee2a7e" />
you'll notice that even though we can now see the boardview and the player, we are unable to move.

to fix this update your player codepage to include `@stats` and movement code.
open the terminal by typing `?` and use `#pages` to list codepages and update your player codepage to:
```
@player
@char 2
@color 11
@cycle 1
:think
#if inputmove do
?inputmove
#else do
?i
#done
#think
```
hit ctrl+s to save, and then ctrl+r to refresh the page.

<img width="1273" alt="image" src="https://github.com/user-attachments/assets/4f964d2a-1406-4836-88cf-8de4e7699141" />
you should now be able to use the arrow keys to move around and your player should now be cyan.

https://bytes.zed.cafe/PrAQt4i8 

### adding a floor to the void
```
@terrain floor
@iswalkable
@char 176
@color 6
```

### sharing your work
```
#share
```

### using gadget
```
#gadget
```

### launching things
talk about how @bullet and #shoot works

### target practice
understanding the messages sent when interacting with bullets

### scroll dialogs
show you how to create simple menus to interact with objects

### moving between boards
show how ops use #boards, and #board command to move the player between boards
show how setting board @stats link boards together
show how an object can move a player to a different #board

### adding sound
explaining #play
a case for #bgplay

### sharing what you have made
explain how to use #share 

### recap
recap with further reading categories listed. 
