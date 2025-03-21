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
these supply objects with generic local variables to use. you do not have to define these stats to use them in your code. but you can default their value to something by defining it.
```
@p1 happy
@p2 100
@p3 -5
```

#### `@light`
when the lights are out on a board, object elements can emit light. 0-10
```
'this sets the light radius to 5
@light 5

'this sets the light off
@light 0

'this sets the light radius to 1
'a radius of 1 means only the object char is visible
@light 1
```

#### `@ispushable`
with this stat set, object elements will be movable by other objects walking into them.
```
'enable being pushed
@ispushable

'disable being pushed
@ispushable 0
```

#### `@isdestructible`
object can be breakable by bullets with this stat set.
```
'same as @isdestructible 1
@isdestructible

'after turning isdestructible on, this
'turns it off
@isdestructible 0
```

#### `@iswalk` `@iswalking`
object can only move over terrain marked with `@iswalk` with this stat set.
```
'switch collision to WALK
@iswalking
```

#### `@isswim` `@isswimming`
object can only move over terrain marked with `@isswim` with this stat set.
```
'switch collision to SWIM
@isswimming
```
