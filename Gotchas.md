# Gotchas

## Event Results

**Always** return `EVENTRESULT` in UI related event functions as the engine expects for:

* `onActivate`
* `onCancel`
* `onKeyPress`
* `onKeyRelease`
* `onFocusEnter`
* `onFocusLeave`
* `onTextInput`
* `onValueChanged`
* `onEnter`
* `onLeave`

And potentially more.

Example:
```c
function onKeyPress(context, event, item)
{
    if (event.keysym == CELL_PAD_CTRL_START)
    {
        return EVENTRESULT_FILTER;
    }

    return EVENTRESULT_CONTINUE;
}
```

## Interpolator Callbacks

Remember to set your object's callback to nil inside the callback, otherwise it will always be called.

```js
object.on_effect_end = (context) => 
{
    object.on_effect_end = nil;
}
```