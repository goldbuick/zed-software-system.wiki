# description
terrain codepages describe non-moving board elements. used to create walls, water, scenery, etc...

<img width="48" alt="image" src="https://github.com/user-attachments/assets/e8d0807a-7022-4a76-81cd-334aafeb4c64" />

# stats

#### `@terrain [name of terrain]`
you use `@terrain` to signal that this is a terrain codepage. and the remainder of the line is used for the name.
```
'sets name to "damp wall"
@terrain damp wall

'sets name to "forest"
@terrain forest

'sets name to "broken wall trap"
@charset broken wall trap
```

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

#### `@isdestructible`
terrain can be breakable by bullets with this stat set.
```
'same as @isdestructible 1
@isdestructible

'after turning isdestructible on, this
'turns it off
@isdestructible 0
```

#### `@iswalk` `@iswalkable` 
terrain can be moved over by walking and bullet elements with this stat set.
```
'switch collision to WALK
@iswalkable
```

#### `@isswim` `@isswimable` 
terrain can be moved over by swimming and bullet elements with this stat set.
```
'switch collision to SWIM
@isswimable
```

#### `@issolid`
terrain cannot be moved over by object elements with this stat set.
with this stat set terrain will block light.
```
'switch collision to SOLID
@issolid
```
