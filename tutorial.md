# description
this is a starter tutorial on how to get a player moving around on the screen!

tl;dr link to a finished example https://bytes.zed.cafe/Frtgcnkh. 
this is for you to use as a working reference while you follow the tutorial.
by the end of the tutorial you should end up with a book like the finished example 👍🏻 

# sections
### starting screen
<img width="1293" alt="image" src="https://github.com/user-attachments/assets/26da0090-877e-4ebe-8527-e17a52cd636e" />

### terminology 

todo: explain common words like, codepage, book, player, zzt, zss, cycle, commands, etc..

### first steps
one of zed.cafe's shortcut keys is ctrl+s. you can save from anywhere and it will update the data in the `#hash` part of the url.

try it now! ctrl+s

<img width="1293" alt="image" src="https://github.com/user-attachments/assets/9e6bc80d-c893-490c-bae9-d0549a5f2c0a" />

you should see a message like 
<img width="649" alt="image" src="https://github.com/user-attachments/assets/f920926b-932f-44f9-be99-7ac5c28c3cfb" />
wrote X number of chars + an abbreviation of the data saved to the url.

the url should now look more like => `https://zed.cafe/#UEsDBAoAAAAIAAAgIgHcACzI...` 

### updating the boardview
in order to have a player moving around on the board we need at least two codepages.

<img width="1312" alt="image" src="https://github.com/user-attachments/assets/f3dbdf4d-6d35-447b-87e3-33b16eb04125" />

use the terminal to create new codepages:
```
@player
```
```
@board test land
```

