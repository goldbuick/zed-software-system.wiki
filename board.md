# description
board codepages describe a 60x25 area of chars. a board is composed of terrain, object, and lighting elements.

<img width="735" alt="image" src="https://github.com/user-attachments/assets/605f7118-f453-41fd-80e1-d96c46b07f8e" />

# stats
#### `@board [name of board]`
you use @board to signal that this is a board codepage. and the remainder of the line is used for the name.
```
'sets name to "welcome to grasstown"
@board welcome to grasstown

'sets name to "castle"
@board castle

'sets name to "round 9"
@board round 9
```

#### `@isdark`
this controls turning the lights off and on.
```
'same as @isdark 1
@isdark

'after turning isdark on, this
'turns the lights back on
@isdark 0
```

#### `@startx` `@starty`
setting these will tell the system what position to default the players to
```
'players will try and spawn at 4,4 when spawning on this board
@startx 4
@starty 4
```

#### `@title`
sometimes we use stats to connect things together. the system finds a board to spawn players on by listing all the board codepages with the `@title` stat.

#### `@exitnorth` `@exitsouth` `@exitwest` `@exiteast`
players are able move to other boards when these exit stats are set. these function the same way we get a `@title` board. we look for a board with a matching stat and then move the player to the board.

```
@board the upper floor
@floor2

@exitsouth floor1
```

```
@board the lower floor
@floor1

@exitnorth floor2
```

#### `@timelimit`
todo

#### `@restartonzap` 
todo

#### `@maxplayershots` 
todo

#### `@over`
todo

#### `@under`
todo

