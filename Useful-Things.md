The [Adhoc API](https://nenkai.github.io/GTAdhocAPI/html/index.html) can be very helpful. It's mostly intended for GT5/6 & above but some few things may apply to GT4.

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

## Disabling/Enable input event pumping/processing

You can stop or enable input events (like `onKeyPress`, etc) by using `MRenderContext.event_mask`:
```c
context.event_mask &= ~0x01; // Untoggles bit 0 which is pad 1 (player 1)
context.event_mask |= 0x02; // Toggles bit 1 which is pad 2 (player 2)
context.event_mask |= 0x04; // Toggles bit 2 for keyboard events
context.event_mask |= 0x10; // Toggles bit 4 for mouse events (MMotionEvent)
```

### GT5/6: 

You can also use `MRenderContext.disableInput`/`MRenderContext.enableInput` 

`MRenderContext.filterKeyEvent` is helpful to flush current events if any.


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
