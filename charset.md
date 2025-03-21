# description
zed.cafe's charset is 256 ascii characters. the default charset is the same charset from zzt.

<img width="262" alt="image" src="https://github.com/user-attachments/assets/41e4d63e-bf4f-4962-8e8e-b84b2f8150cf" />

charsets start out blank, but you can use a `@loader` to read binary data into a charset.
we put together a [tutorial](charsettutorial) detailing how to do this!

# stats
#### `@charset [name of charset]`
you use `@charset` to signal that this is a charset codepage. and the remainder or the line is used for the name.

```
'sets name to "dark castle"
@charset dark castle

'sets name to "retroblast"
@charset retroblast

'sets name to "very old chars"
@charset very old chars
```


