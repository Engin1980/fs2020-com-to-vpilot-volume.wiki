# Keyboard hooks & Mapping

This section in the config file are used to define keyboard shortcuts and their respective actions.

**Note**: Be aware that already defined shortcuts or duplicit shortcuts may not work or behave irregularly.

The shortcut mapping is a list of items, where every item has:
* `Keys` key defining a sequence of used keys. Available modifiers are `Ctrl`, `Alt`, `Shift` and `Win`. The modifiers are combined together using `|` char. The modifiers are separated from keys using `+` char. The name of the key follows, e.g., `V`, `End`, `PageUp` or `F5`. If multiple keys are defined (so called key-chord), they must have all the same modifiers and the keys are separated by `,`. For example: `Ctrl|Alt+Home`, `Ctrl|Alt+V,PageUp`, or simple `V`.
* `Adjust` or `Set` key. **Only exactly one must be set.**
  * `Adjust` key defines the *relative* change w.r.t. to the current volume level, e.g. `+10` (add 10), `-5` (subtract 5). It is ensured that the final volume is always in the bounds of `0-100`. 
  * `Set` key defines the *absolute* change to the current volume level, e.g. `0` (set zero = mute), `100` (set 100% - full volume).

## Eample of default mapping

The default definition in `appsettings.json` is:
```
...

"KeyboardMappings": [
  {
    "Adjust": 10,
    "Keys": "Ctrl|Alt+PageUp"
  },
  {
    "Adjust": -10,
    "Keys": "Ctrl|Alt+PageDown"
  },
  {
    "Set": 100,
    "Keys": "Ctrl|Shift|Alt+PageUp"
  },
  {
    "Set": 0,
    "Keys": "Ctrl|Shift|Alt+PageDown"
  }
],

...
```

To disable the keyboard shortcuts, use empty section:
```
...

"KeyboardMappings": [],

...
```