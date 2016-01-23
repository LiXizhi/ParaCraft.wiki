<!-- BEGIN_AUTOGEN: do NOT edit in this block -->

**command: `/mode`**

**quick ref:**
> /mode [game|edit|tutorial]

**description:**

```
locking game mode to the given value. 
Once locked, user will not be able to toggle unless with command line. 
@param game: in game mode, one can use /addrule command to define world rules
@param edit: in edit mode, everything is editable. 
@param tutorial: tutorial mode is same as edit mode, except that mouse picking 
is only valid if there is a ending block(id=155) below. 
e.g.
/mode game     :lock to game mode
/mode edit     :lock to edit mode
/mode          :unlock and toggle between game/edit mode. 
/mode tutorial 
```

<!-- END_AUTOGEN-->
