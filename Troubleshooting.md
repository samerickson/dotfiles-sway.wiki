TROUBLSHOOTING
==============
This page containes minor fixes or hacks to problems that may arise
while using these dotfiles.

Image Previews In Ranger
------------------------
If you are using [ranger](https://github.com/ranger/ranger) as a file manager,
image previews are not working, first check to make sure you are using 
[kitty]() as there are issues with other terminals trying to use `w3m` to preview
the images on `wayland`. If that doesnt fix your issues, check the `~/.config/ranger/rc.conf` for the following settings:
```
set preview_images true
set preview_images_method kitty
```
If the configuration files are not present, enter `ranger --copy-config=all`.

Finally: you man need to install `python-pillow` manually using:
```
sudo pacman -S python-pillow
```


