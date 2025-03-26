# description
running object elements in zed.cafe can create rows of text and hyperlinks.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e00c0c6b-80f7-4938-9a84-d7fe2a9f09a8" />

the code below produces the scroll above.
```
@andy
@cycle 1
#end

:touch
"-=-=-=-
"Hello
"-=-=-=-
"
"below are some choices:
!dothing1;Thing 1
!dothing2;Thing 2
!dothing3;Thing 3
#end
```

# features
### `text $formatting` 

`$` we used to use the $ sign to denote centering a line of text in ZZT scrolls.
right now zed.cafe does not support this but plans to.
when it comes to zed.cafe it treats the `$` as a mechanism for outputting special values.

`$color` we can customize the color of the text

`$<0-255>` we can inject ascii characters into the text

`$<name of flag|stat>` we can also output the value of a flag, or one of the p1, p2, etc... stats.

### `!hyperlinks`

#### `!<target>;[Label]`
a clickable row that sends a message.
```
!explode;Explode!!!!!
#end
:explode
kaboom
#die
```

#### `!<target> hotkey <hotkey>;[Label]`
a clickable row that sends a message.
affords you assigning a hotkey that sends the same message.
```
!explode hotkey ctrl+e;Explode!!!!!
#end
:explode
kaboom
#die
```

#### `!<target> select <text1> <value1> [<text2> <value2>];[Label]`
this will show the current value of target.
if target is a stat, it will show the value of the stat.
if target is a flag, it will show the value of the stat.
players can also cycle through the different values specified by the select hyperlink.
```
!p1 select sleepy 1 awake 2 angry 3 ultra 4;How angry???
#end
```

#### `!<target> number [min] [max];[Label]`
this will show the current value of target.
if target is a stat, it will show the value of the stat.
if target is a flag, it will show the value of the stat.
```
'valid range 0 - 31
!p1 number;Wiggle factor

'valid range 0 - 3
!p1 number 3;Wiggle factor

'valid range 10 - 20
!p1 number 10 20;Wiggle factor
```

#### `!<target> text;[Label]`
this will show the current value of target.
if target is a stat, it will show the value of the stat.
if target is a flag, it will show the value of the stat.
```
!p1 text;Secret name
```

#### `!copyit <content>;[Label]`
when a user activates a copyit hyperlink it copies the given content into your clipboard.
```
!copyit just some random text;Secret message
```

#### `!openit <content>;[Label]`
when a user activates a openit hyperlink it opens the given url in a new browser tab.
```
!openit https://google.com;Doot
```




