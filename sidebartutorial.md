# description
this is a short tutorial on how to create quick ui for your game on zed.cafe.
if you have not done so, it is recommended that you first do the starter [tutorial](tutorial).

<img width="1263" alt="image" src="https://github.com/user-attachments/assets/df1f8091-a532-49d3-a0c3-8432ddc3a654" />

tl;dr link to a finished example https://bytes.zed.cafe/msbRlwl7.
this is for you to use as a working reference while you follow the tutorial.
by the end of the tutorial you should end up with a book like the finished example 👍🏻 

# sections
### what is the sidebar?
we get the concept of the sidebar from the blue menu area from ZZT. it is a space that shows hotkeys and player information.

![image](https://github.com/user-attachments/assets/de908f87-12cc-4e94-a069-65d612a345ca)

### default sidebar
when you are creating your book, things start out blank.
so the default sidebar is actually NO SIDEBAR.

![image](https://github.com/user-attachments/assets/1d27a0f0-bc08-4c1b-9247-2a43b88aca81)

### updating the boardview
in order to have a sidebar we need a player moving around on the board.
to do this you need at least two codepages:
* `@player`
* `@board any name will work`

<img width="1312" alt="image" src="https://github.com/user-attachments/assets/f3dbdf4d-6d35-447b-87e3-33b16eb04125" />

use the terminal to create new codepages:
```
@player
```
```
@board test land
```
update your board codepage to include a `@title` stat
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
you should now be able to use the arrow keys to move around and your player should now be cyan

https://bytes.zed.cafe/PrAQt4i8 

### adding a sidebar
when an object element has lines of text and hyperlinks it creates a scroll for the player to interact with.
we are able to add a sidebar when the player element's code has lines of text and hyperlinks.

![image](https://github.com/user-attachments/assets/1a722816-3aec-4d6f-852f-414795799ffa)

open the terminal by typing `?` and use `#pages` to list codepages and update your player codepage to:
```
@player
@char 2
@color 11
@cycle 1
"
" example 
"   sidebar
"
:think
#if inputmove do
?inputmove
#else do
?i
#done
#think
```
hit ctrl+s to save, and then ctrl+r to refresh the page.

![image](https://github.com/user-attachments/assets/add67829-fc29-49be-ad69-3f5eca7761cb)

one of the things to expect is crashes when changing code while things are running.
when you encounter crashes with your player, running `#endgame` from the terminal will restart your player.

![image](https://github.com/user-attachments/assets/ddcff63a-da48-42f9-9744-47ea264ffd33)
after running `#endgame` you should be able to move around *AND* have a sidebar.

### updating the sidebar
let's add a simple hotkey to our sidebar. open your player codepage and update it to:
```
@player
@char 2
@color 11
@cycle 1
"
" example 
"   sidebar
"
!hideit hotkey h;hide it
:think
#if inputmove do
?inputmove
#else do
?i
#done
#think
```
now after updating your player code, run `#endgame` from the terminal to see the hotkey on the sidebar.

![image](https://github.com/user-attachments/assets/b72d091c-afdc-4828-a086-de324ed03635)

note, the sidebar is present and the player is moveable.

### hiding the sidebar
now that we have updated the sidebar we need to make the hotkey actually work! open your player codepage and update it to:
```
@player
@char 2
@color 11
@cycle 1
"
" example 
"   sidebar
"
!hideit hotkey h;hide it
:think
#if inputmove do
?inputmove
#else do
?i
#done
#think
:hideit
"
?i#think
```
since the hyperlink's target is `hideit`, we add a `:hideit` label 👍🏻 
and to clear the sidebar in zed.cafe you send a single empty line of text.
one of the simplest ways of doing this is with a blank double quote line.

`"                          `

after adding the blank line we need to wait for the next tick.

`?i#think` this will `idle` and then return to the main `#think` loop.

hit ctrl+s to save, and then ctrl+r to refresh the page.

now trying pressing the H key! the sidebar should disappear and it should look like this:

<img width="1273" alt="image" src="https://github.com/user-attachments/assets/4f964d2a-1406-4836-88cf-8de4e7699141" />

### showing the sidebar
how do we get the sidebar back? one way is to run `#endgame`. but if we had a message we could send named `showit` since we already have a message called `hideit`. we could get the sidebar back! open your player codepage and update it to:
```
@player
@char 2
@color 11
@cycle 1
:showit
"
" example 
"   sidebar
"
!hideit hotkey h;hide it
:think
#if inputmove do
?inputmove
#else do
?i
#done
#think
:hideit
"
?i#think
```
here we've added the `showit` label right after `@cycle`
```
@cycle 1
:showit
"
```
the next question to solve is how do we send the `showit` message to the player without a sidebar??

<img width="1346" alt="image" src="https://github.com/user-attachments/assets/665d3aba-fdde-441f-b431-62ef6ba16a4c" />

open the terminal by typing `?` and type `#showit`.
you should expect to see sidebar again like this:

![image](https://github.com/user-attachments/assets/b72d091c-afdc-4828-a086-de324ed03635)

and that's about it! you can think of the sidebar as a persistent side-scroll driven by the `@player` codepage.