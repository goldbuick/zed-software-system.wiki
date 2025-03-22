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

### `!hyperlinks`

#### `!<target>;[Label]` basic
a clickable row that sends a message.
```
!explode;Explode!!!!!
#end
:explode
kaboom
#die
```

#### `!<target> <hotkey>;[Label]` hotkey
a clickable row that sends a message.
affords you assigning a hotkey that sends the same message.
```
!explode ctrl+e;Explode!!!!!
#end
:explode
kaboom
#die
```



