## Floating windows
![image](https://user-images.githubusercontent.com/12015256/180715914-fed08973-de05-42dc-9ebe-bdaad820c45f.png)

Entries can be added either manually or by using the `Add floating rule...` option from the `...` menu of the window actions bar (top window border).

### Automatically float by process name
All windows created by the processes listed here will run in floating mode. Floating mode can be toggled off on a per-window basis using the `Float window` keybindings (default: `F`). Regular expressions may be used: `notepad.*` to match `notepad` and `notepad++`. 

### Automatically float by window class
All windows with a matching window class will run in floating mode. Floating mode can be toggled off on a per-window basis using the `Float window` keybindings (default: `F`). Regular expressions may be used: `OperationStatusWindow[\d]` to match `StatusWindow0` through `StatusWindow9`. 

[See here (MSDN)](https://docs.microsoft.com/en-us/windows/win32/winmsg/about-window-classes) for more about windows classes and some standard ones.