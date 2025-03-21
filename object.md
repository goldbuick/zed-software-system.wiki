# description
object codepages describe the main motile unit of zed.cafe. as a dev you can create a `@player` codepage to describe how your player looks and moves through the game.

<img width="46" alt="image" src="https://github.com/user-attachments/assets/fde1c0f8-b7b3-455d-aff9-ba3f0907a8bd" />

# stats
#### `@[name of object]`
the default kind of codepage is a board object element. so `@object ham` is the same as `@ham` 

#### `@char`
this controls which ascii char is used for the element. 0-255
```
@char 3
```

#### `@color`
this sets the fg color of the char. 0-15
```
@color 15
```

#### `@bg`
this sets the bg color of the char. 0-15
```
@bg 0
```

#### `@cycle`
changes the frequency of execution. 1-255 default is 3
```
'this object ticks once per second
@cycle 15
```

#### `@p1` `@p2` `@p3`
#### `@light`
#### `@stepx`
#### `@stepy`
#### `@ispushable`
#### `@isdestructible`
#### `@iswalk` `@iswalking`
#### `@isswim` `@isswimming`
