## Saving your bacon

If you already have this WM installed and lose your way or don't remember bindings
then press <kbd>Win</kbd><kbd>/</kbd><kbd>/</kbd> to bring up the 'xmonad
prompt' and use this handy list of aliased actions. If you use this a lot and
would like to request additional actions for this menu then raise an issue.


#### WM Commands

| Command | What it does                                               |
|---------|------------------------------------------------------------|
| inc-win | increases the count of possible windows in the master area |
| dec-win | the opposite of `inc-win`                                  |
| struts  | toggles any 'struts', this will remove polybar from screen |
| lock    | activates the screensaver                                  |
| kill    | close the currently focused application                    |


#### Media Commands

| Command | Media action taken       |
|---------|--------------------------|
| mplay   | toggle play-pause state  |
| mpause  | toggle play-pause state* |
| mstop   | stop player              |
| mnext   | skip to next song        |
| mprev   | skip backward            |
| mdown   | decrease volume by 5%    |
| mup     | increase volume by 5%    |
| mmute   | mutes the sink           |


## Binding table

Installing is all well and good but if you log in and don't know how to launch
anything there could be trouble. Familiarise yourself with some of these useful
bindings. A full list will be available on the wiki.

In all of the below, <kbd>M</kbd> is the Windows key (or whatever your Mod4 is)
and <kbd>S</kbd> is Shift. The keys are not chords, they are sequences. 
<kbd>M</kbd> <kbd>Return</kbd> means "press your Windows key, let it go, then press 
Return". The only key chords are those using the shift key (<kbd>S</kbd>). 

| Key Binding                              | Action                             |
|------------------------------------------|------------------------------------|
| <kbd>M</kbd> <kbd>Return</kbd>           | Launch terminal                    |
| <kbd>M</kbd> <kbd>p</kbd>                | Spawn dmenu to launch applications |
| <kbd>M</kbd> <kbd>Space</kbd>            | Change to the next layout          |
| <kbd>M</kbd> <kbd>Tab</kbd>              | Move to next window                |
| <kbd>M</kbd> <kbd>S</kbd>-<kbd>Tab</kbd> | Move to previous window            |
| <kbd>M</kbd> <kbd>q</kbd> <kbd>q</kbd>   | Quit XMonad                        |
| <kbd>M</kbd> <kbd>q</kbd> <kbd>m</kbd>   | Open the power menu                |
| <kbd>M</kbd> <kbd>1</kbd>..<kbd>8</kbd>  | Change to workspace 1 thro' 8      |
| <kbd>M</kbd> <kbd>\`</kbd>               | Launch scratchpad terminal         |
| <kbd>M</kbd> <kbd>a</kbd> <kbd>q</kbd>   | Close application                  |
