## Calling a function with a delay

```c
context.addTimeOut("myFunctionTimeout", (context) => 
{
    // ...
}, context);
context.setTimeOut("myFunctionTimeout", 0.5); // Will be called in 0.5s
```

## Loading a script into current module
```c
<module>.load("path_to_script"); // no .adc extension
```

## Playing a SFX
```c
main::sound.play(sfx_name); // i.e "cursor"
```

## Opening a dialog
```c
DialogUtil::openConfirmDialog(context, DialogUtil::..., message);
```

## Setting Current Cursor
```c
CursorUtil::setCursor(context, cursor_name);
```

## Localized Text

#### GT5
```c
// GT4/5
// Get the specified string at specified category & key
context.translate(category, key); 

// Page & category are combined i.e MyRoot::MyCategory)
context.translate(page, category, mode);
```

#### GT6
```c
manager.translate(category, key);
```

## UI

### Iterating through widget composites (lists)

```c
for (var it = <widget>.first; it != nil; it = it.next_widget)
{
    // ...
}
```

### Setting Focus on a Widget
```c
<module>.setFocus(widget); // example: ROOT.setFocus(my_widget);
```

### Waiting

```c
context.wait(seconds_float) // example: 0.5
```
