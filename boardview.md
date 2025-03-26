# description
the boardview is a 60x25 char area shown in the space the sidebar does not take up.
focus will remain on the player and pan accordingly to keep the player visible.

<img width="1255" alt="image" src="https://github.com/user-attachments/assets/5d300099-6f50-49f4-8ef3-be53a8759f5b" />

# features
### terrain layer
the base layer of a board is made up of terrain elements. each is a single char with color & bg values.

### object layer
all moving elements are on the object layer. each object element can run code and have lighting enabled.

### lighting layer
a fast simple raycast + shadow engine.
objects do not fully obscure light.
however solid terrain elements do.

![image](https://github.com/user-attachments/assets/1d7915d6-0adb-4c90-8ebf-a597916042bf)
