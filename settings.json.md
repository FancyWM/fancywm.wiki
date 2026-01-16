## Config file
The configuration file used by FancyWM is `settings.json`. It's location depends on the type of package you used:
 - Store install - uses `%AppData%\FancyWM` if it already exists. If not, it creates and uses `%localappdata%\Packages\2203VeselinKaraganev.FancyWM_9x2ndwrcmyd2c\LocalCache\Roaming\FancyWM`. If `%localappdata%\Packages\2203VeselinKaraganev.FancyWM_9x2ndwrcmyd2c\LocalCache\Roaming\FancyWM` exists, it is always used.
 - Manual install - uses `%AppData%\FancyWM`

Any change to the application settings is immediately written to that file. Users should only edit the file whilst FancyWM is *not running*. 
## Default config file
```json
{
  "ActivationHotkey": "Shift_Win",
  "ActivateOnCapsLock": false,
  "ShowStartupWindow": false,
  "NotifyVirtualDesktopServiceIncompatibility": true,
  "AllocateNewPanelSpace": true,
  "AutoCollapsePanels": true,
  "AutoSplitCount": 2,
  "DelayReposition": true,
  "AnimateWindowMovement": true,
  "ModifierMoveWindow": false,
  "ModifierMoveWindowAutoFocus": false,
  "WindowPadding": 4,
  "PanelHeight": 18,
  "PanelFontSize": 12,
  "ShowFocus": false,
  "ShowFocusDuringAction": true,
  "OverrideAccentColor": false,
  "CustomAccentColor": "#0064FFFF",
  "Keybindings": {
    "ToggleManager": "Activation F11",
    "RefreshWorkspace": "Activation R",
    "Cancel": "Activation Escape",
    "MoveFocusLeft": "Activation Left",
    "MoveFocusUp": "Activation Up",
    "MoveFocusRight": "Activation Right",
    "MoveFocusDown": "Activation Down",
    "ShowDesktop": "Activation D",
    "CreateHorizontalPanel": "Activation H",
    "CreateVerticalPanel": "Activation V",
    "CreateStackPanel": "Activation S",
    "PullWindowUp": "Activation Enter",
    "ToggleFloatingMode": "Activation F",
    "MoveLeft": "Activation LeftCtrl+Left",
    "MoveUp": "Activation LeftCtrl+Up",
    "MoveRight": "Activation LeftCtrl+Right",
    "MoveDown": "Activation LeftCtrl+Down",
    "SwapLeft": "Activation LeftShift+Left",
    "SwapUp": "Activation LeftShift+Up",
    "SwapRight": "Activation LeftShift+Right",
    "SwapDown": "Activation LeftShift+Down",
    "IncreaseWidth": "Activation Oem6",
    "IncreaseHeight": "Activation Oem7",
    "DecreaseWidth": "Activation Oem4",
    "DecreaseHeight": "Activation OemSemicolon",
    "SwitchToPreviousDesktop": "Activation Q",
    "SwitchToLeftDesktop": "Activation Z",
    "SwitchToRightDesktop": "Activation X",
    "SwitchToDesktop1": "Activation D1",
    "SwitchToDesktop2": "Activation D2",
    "SwitchToDesktop3": "Activation D3",
    "SwitchToDesktop4": "Activation D4",
    "SwitchToDesktop5": "Activation D5",
    "SwitchToDesktop6": "Activation D6",
    "SwitchToDesktop7": "Activation D7",
    "SwitchToDesktop8": "Activation D8",
    "SwitchToDesktop9": "Activation D9",
    "MoveToPreviousDesktop": "Activation LeftShift+Q",
    "MoveToLeftDesktop": "Activation LeftShift+Z",
    "MoveToRightDesktop": "Activation LeftShift+X",
    "MoveToDesktop1": "Activation LeftShift+D1",
    "MoveToDesktop2": "Activation LeftShift+D2",
    "MoveToDesktop3": "Activation LeftShift+D3",
    "MoveToDesktop4": "Activation LeftShift+D4",
    "MoveToDesktop5": "Activation LeftShift+D5",
    "MoveToDesktop6": "Activation LeftShift+D6",
    "MoveToDesktop7": "Activation LeftShift+D7",
    "MoveToDesktop8": "Activation LeftShift+D8",
    "MoveToDesktop9": "Activation LeftShift+D9",
    "SwitchToPreviousDisplay": "Activation E",
    "SwitchToDisplay1": "Activation F1",
    "SwitchToDisplay2": "Activation F2",
    "SwitchToDisplay3": "Activation F3",
    "SwitchToDisplay4": "Activation F4",
    "SwitchToDisplay5": "Activation F5",
    "SwitchToDisplay6": "Activation F6",
    "SwitchToDisplay7": "Activation F7",
    "SwitchToDisplay8": "Activation F8",
    "SwitchToDisplay9": "Activation F9",
    "MoveToPreviousDisplay": "Activation LeftShift+E",
    "MoveToDisplay1": "Activation LeftShift+F1",
    "MoveToDisplay2": "Activation LeftShift+F2",
    "MoveToDisplay3": "Activation LeftShift+F3",
    "MoveToDisplay4": "Activation LeftShift+F4",
    "MoveToDisplay5": "Activation LeftShift+F5",
    "MoveToDisplay6": "Activation LeftShift+F6",
    "MoveToDisplay7": "Activation LeftShift+F7",
    "MoveToDisplay8": "Activation LeftShift+F8",
    "MoveToDisplay9": "Activation LeftShift+F9"
  },
  "ProcessIgnoreList": [
    "Taskmgr"
  ],
  "ClassIgnoreList": [
    "OperationStatusWindow",
    "RAIL_WINDOW"
  ],
  "RemindToRateReview": true,
  "ShowContextHints": true,
  "MultiMonitorSupport": true,
  "SoundOnFailure": true
}
```

## `ActivationHotkey`
This option controls the Activation hotkey and may be set to one of the following options:
- `LWin_LShiftKey` - Shift + Win
- `LWin_LControlKey` - Control + Win
- `LWin_LMenu` - Alt + Win

Despite the values designating the left variant of each modifier key, FancyWM does not distinguish between left and right modifier keys.

## `ShowStartupWindow`
Set to `false` to disable the startup window.

## `AllocateNewPanelSpace`
Set to `false` to not create empty space in new panels.

<img src="https://user-images.githubusercontent.com/12015256/190961883-963f7261-8317-4986-a2fc-2c14c447d79b.png" width="480" />

## `AnimateWindowMovement` 
Set to `false` to disable window animations.

## `AutoCollapsePanels`
Set to `true` to automatically remove panels left with one window (does not apply when the panel is first created). 

<img src="https://user-images.githubusercontent.com/12015256/190962214-dfa39cad-0832-4aaa-b001-395b20f0e694.png" width="480" />

## `WindowPadding`
Control the size of the gap between windows. The unit is pixels (100% DPI).

<img src="https://user-images.githubusercontent.com/12015256/190962923-76193e67-e28c-4fa9-9507-a2c9e1300c7f.png" width="480" />

## `PanelHeight`
Control the height of the panel. The unit is pixels (100% DPI).

<img src="https://user-images.githubusercontent.com/12015256/190962646-bc0f602f-2cd8-4bb6-b629-da9481bb154c.png" width="480" />

## `PanelFontSize`
Control the font size of the panel. The unit is pixels (100% DPI).

<img src="https://user-images.githubusercontent.com/12015256/190963179-bd604d23-b7dd-4cd9-842f-096271934f83.png" width="480" />

## `ShowFocusDuringAction`
Set to `false` to disable the focused window highlight during a action sequence. 

<img src="https://user-images.githubusercontent.com/12015256/190963654-32d0fca8-a3f8-42b8-ac7f-1eb9990c75bc.png" width="480" />

## `OverrideAccentColor`
Use the `CustomAccentColor` as an accent color.

## `CustomAccentColor`
A custom color to be used as an accent color. Format: `#AARRGGBB`. Set `OverrideAccentColor` to `true` to enable.

<img src="https://user-images.githubusercontent.com/12015256/190964023-4e5611ab-a8eb-46e1-bbaf-bcbd23d45b51.png" width="480" />

## `ShowContextHints`
Set to `false` to disable the list of available actions which is shown after pressing the Activation hotkey and remaining idle for 1s.

## `MultiMonitorSupport`
Set to `false` to enable FancyWM on the systems' primary display only.

## `SoundOnFailure`
Disable sound when an action fails.