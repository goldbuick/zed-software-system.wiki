# description
loader codepages describe event handlers. and events come from a variety of sources, external, user input, etc...

here is an example loader that triggers on the audio enabled event. [https://bytes.zed.cafe/hIcI5czy](https://bytes.zed.cafe/hIcI5czy)

# stats

#### `@loader [name of loader]`
you use @loader to signal that this is a loader codepage. and the remainder of the line is used for the name.

#### `@event`
when events happen in zed.cafe they are given a name, and a format
```
'this means this loader will run on the audioenabled event
@event audio
```

matching is done via regex.
```
'this means this loader will run on any event that starts with "chat:message:"
@event ^chat:message:
```

#### `@format`
when events happen in zed.cafe they are given a format and a name.
matching is done via regex.
```
'this means this loader will run on any event that has json content
@format json
```
