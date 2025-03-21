# description
zed.cafe's palette is 16 color 0-15. the default palette is the same palette from zzt.

![image](https://github.com/user-attachments/assets/b4639cc8-6655-4ff8-a08a-5ea3123da9a0)

# stats
#### `@palette [name of palette]`
you use `@palette` to signal that this is a palette codepage. and the remainder or the line is used for the name.

```
'sets name to "mid day"
@palette mid day

'sets name to "fullbright"
@palette fullbright

'sets name to "before the storm"
@palette before the storm
```

#### `@color0` ... `@color15`
with these range of stats you can alter the colors of the palette.
```
@palette mid day
@color0 #000000
@color1 #0000ff
```

it can be a CSS-style string. for example:
```
@color0 rgb(250, 0,0)
@color1 rgb(100%,0%,0%)
@color2 hsl(0, 100%, 50%)
@color3 #ff0000
@color4 #f00
@color5 red
```
