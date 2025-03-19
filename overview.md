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
the cli gives the main player (operator) the ability to make changes to the running codepages

### codepage editor
syntax highlighted zss code editor

### board view
the main stage area of the game, scrolling view that takes up the space the sidebar does not use

### sidebar scroll
instead of having a fixed sidebar like zzt, zed.cafe uses scroll elements. so you build your sidebar from lines of text & hyperlinks

### object scroll
zed.cafe's equivalent of a zzt scroll, opened by objects that have lines of text & hyperlinks

### gadget scroll
a debug/manual edit tool for elements on a board

### eight track synth
the commands `#play` and `#bgplay` are joined by `#synth` an 8 channel retro synth powered by https://tonejs.github.io/ 

### built-in integrations 
currently you can connect to twitch chat, and broadcast to twitch. also have built-in `#tts`. https://streamer.bot/ and https://elevenlabs.io/ coming next.

### mobile ui
we want to be able to play and participate from phones too!
