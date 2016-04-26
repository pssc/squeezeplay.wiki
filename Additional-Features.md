#  Released
## Pi
* Audio Out Selection
* DispmanX Graphic Acceleration
* DispmanX multi screen support
* Image cache scaled to device.
* Offical Pi LCD Support

## Linux
* ALSA device selection
* ALSA Mixer Access
* Console Blanking 
* back light power
* tslib Touch screen support via tslib (tested Pi LCD, fbtft, wareshare, hid-multitouch, and hid-touchscreen)
* InputMapper for mapping HID event devices to local/remote.
* VNCL4010 Adafruit based sensor for proximity power on (back light level in dev)
* HDMI-cec control.
* Improved signal handling
* Standard watchdog support & marker file ( /tmp/jive )
* i2c bus support
* wicd Support

## General
* HTTP Proxy Support (Must support connect on 80 and 443)
* SSH tunnelled LMS Support (option via proxy supporting connect on 22/(target ssh port))
* AutoSkin(From SBT) Support for theme switching for touch/remote access (skins are selectable)
* HDSkin -- enhanced resolution and set-up as a remote skin.
* HDGridSkin
* Improved Caching
* Preaching of playlists/now playing items.
* Improved support for running on Linux devices.
* Individual Screen Saver time-outs available for stop & play.
* Improved event loop
* Improved Frame loop and Task scheduling
* Improved timer System
* Improved Quit handling
* Off-stage call back handler for Applets
* Enhanced NowPlaying Visualiser options
* Optimised Window Transitions
* Target framerate set at start.
* Improved Server discovery using tasks.
* Improved UDAP support with additional commands for local player control
* Additional Key to action mapping.
* 800x480Skin Touchscreen.
* View Port based Scaling Available for Skins/Screen Savers.
* Clock ScreenSaver partially converted using above.
* Images can be resized in squeezeplay.
* Improved Start-up 
* Improved theme loading
* FrameWork for settings/menus based on setting meta information
* Power Off Timer
* Remember NowPlaying screen
* New HDSkin visualiser options
* Selectable & Scalable Analogue VUMeters (Currently HDSkin and 800x480 Skins)
* Option to goto NowPlaying on player connect
* ImageSourceLocalStorage Scaling or disable limit

# Development
## linux
* backlight level
* VNCL4010 Adafruit based sensor light level
* SSH tunnel paring with server.
* Server based setting available for Applets
* Touch Screen Detection and Calibration

## General
* Wallpaper Handling and filtering/Scaling