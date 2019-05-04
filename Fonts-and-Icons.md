# Fonts and Icons
Fonts and icons are an interesting subject, and if you are using a minimal installation on Arch Linux, you have probably discovered that there are more difficult than you would have thought, given that most mainstream operating systems (i.e windows and macOS) and most Desktop Environments come completely pre-configured. This page contains the basic information needed to get your work space setup to your liking.

Console fonts for HiDPi Displays
--------------------------------
If you are not using a [Display Manager](https://wiki.archlinux.org/index.php/Display_manager), and you have a HiDPi display, then you have this issue that your login console font is very small. You can fix this by installing `terminus-font` and modifying `/etc/vconsole.conf` to contain the following:

```
FONT=ter-v32n
```

Now the next time you boot your console font will automatically be changed to `ter-v32n` which is significantly larger than the default font.

Icons are not displaying in waybar
----------------------------------
For this you need to have `otf-font-awesome` installed. If that does not work try: `ttf-symbola` or `ttf-emojione` note that these are both `aur` packages.


Everything in my browser is monospace
-------------------------------------
You can test this by going to https://wiki.archlinux.org. If everything is `monospace` it means that your `~/.config/fontconfig/fonts.config` is not properly configured, or you do not have any other fonts installed. 

Start by grabbing a complete font collection such as:

1. Google Noto: `noto-fonts`
2. Liberation fonts: `ttf-liberation`
3. Ubuntu fonts: `ttf-ubuntu-font-family`
4. Microsoft fonts: `ttf-ms-win10`

Then make changes to you `~/.config/fonts/font.conf` file. If that files does not exist, create it using your favorite text editor.

Note that in order to use the following you need to install `ttf-liberation`.
```
<?xml version='1.0'?>
<!DOCTYPE fontconfig SYSTEM 'fonts.dtd'>
<fontconfig>
	<alias>
		<family>serif</family>
		<prefer><family>Liberation Serif</family></prefer>	
	</alias>
	<alias>
    	<family>sans-serif</family>
    	<prefer><family>Liberation Sans</family></prefer>
	</alias>
	<alias>
    	<family>sans</family>
    	<prefer><family>Liberation Sans</family></prefer>
  	</alias>
  	<alias>
    	<family>monospace</family>
    	<prefer><family>Liberation Mono</family></prefer>
</alias>
</fontconfig>
```
