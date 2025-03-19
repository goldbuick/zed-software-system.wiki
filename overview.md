# description

when you first visit https://zed.cafe it should default to a blue open terminal. 

<img src="https://github.com/goldbuick/zed-software-system/blob/main/rez/empty-terminal.png"  width="600">

the terminal is one of the ways you interact with games and software on zed.cafe.
* press esc to close the terminal
* type ? to open the terminal

content on zed.cafe is made up of **codepages** organized into **books**. what is a codepage? 
* a unit of content that is code + data
* you describe the **kind** of data you want with `@stats`
* you can update different `@stats` on the data stored in the codepage.

what kinds of codepages are there?
* `@object` - all moveable chars are made with objects
* `@terrain` - terrain is not moveable and is used to create floor / wall / water
* `@board` - boards contain terrain & objects and show the player
* `@loader` - loaders handle a broad range of events
  * used to include external input into your game - twitch chat, streamerbot(soon)
  * used to import external content into your game - zzt, charset, palette, text, and json files
* `@charset` - we are limited to one active charset at a time, but a book can have several to switch between
* `@palette` - we are limited to one active palette at a time, but a book can have several to switch between 

# features

### terminal cli

### codepage editor
<img src="https://github.com/goldbuick/zed-software-system/blob/main/rez/codepage-terminal.png"  width="600">

* board view
* sidebar scroll
* gadget scroll

# codepages
<img src="https://github.com/goldbuick/zed-software-system/blob/main/rez/page-list-terminal.png"  width="600">


