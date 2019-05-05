# Keybindings
Anything that you can do with a command line, you can also do with keybindings. To see how to bind keys see the `.config/sway/config` in this repository.

## Multi-keys
For the most part binding keys is pretty easy, but it is not always clear what keys map to which keycode. This can be determined by using the package [screenkey](https://github.com/wavexx/screenkey) which displays keypresses on screen. You can use this to map those keys to various functions in sway.

## Specifying window ids
To make windows behave in a specific way, like floating on startup, you can use `for_window [app_id=""]`.
For example, lets say you want to have a terminal spawn when you press `$mod+return` and you want a floating terminal to spawn when you press `$mod+Shift+Return` then your configuration file would look like the following:
```
for_window [app_id="terminal_scratchpad"] move scratchpad, resize set 1000 400

bindsym $mod+Return exec termite
bindsym $mod+return exec termite --name=terminal_scratchpad; scratchpad show
```
