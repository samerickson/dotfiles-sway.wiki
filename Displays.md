# Displays
There are a number of things that are really nice about sway in terms of display handing,
and others that just do not operate as you think they would.

## Configuring external displays
For the most part connecting an external display just works. That being said there are some
quirky things that arise when trying to use an external display of various pixel densities.

The nice thing about sway is that you can configure your settings for each display entirely
independently. For example, the main display on my laptop is 2880x1800 and is whats
considered a HiDPi display. My external monitor is 1920x1080. Scaling the output to match 
the higher pixel density of my laptop is easily done by getting the name of the display 
using the command `swaymsg -t get_outputs` then adding the following to my `~/.config/sway/conf`
```
output <name-of-display> scale 2
```

Then at first glance connecting my external monitor seems to just configure itself, until you
try to use certain apps, such as `firefox`, which appears blurry on the laptops monitor, but fine
on the external monitor. This can be solved my properly configuring your displays in your
`~/.config/sway/config` file:
```
# Add hidpi scaling to laptop monitor
output <main-display-name> scale 2

# Set location and scale of laptop monitor
output <main-display-name> pos 0 0 res 2880x1800

# Set the location and resolution of external monitor.
output <external-display-name> pos 1800 0 res 1920x1080
```

For more information on the subject see `man 5 sway`. 
