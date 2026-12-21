# Keyboard

What the special keys do on Fedora 45 with GNOME 51:

| Key | Sends | By default |
|---|---|---|
| M1 to M4 | Unknown keys | Nothing. [Fix](#m1-to-m4) |
| F5 | Super+Print | Nothing, but it can be set as a shortcut in GNOME |
| F6 (performance) | `XF86PerformanceMode` | Nothing. [Fix](#performance-key-f6) |
| F7 | F20 | Mutes the microphone |
| F8 | Super+P | GNOME's shortcut for switching displays, not tested with an external display |
| F12 | Print | Takes a screenshot |
| Keyboard backlight | Nothing | The backlight changes, but Linux is not told, so GNOME shows no pop-up |

## M1 to M4

**Problem:** the keyboard sends a different code for each key, but Linux does not know what
they mean, so GNOME cannot use them.

**Fix:** name them Launch1 to Launch4. Create the file
`/etc/udev/hwdb.d/61-aa18250-keyboard.hwdb` with this content (each `KEYBOARD_KEY` line
must start with a space):

```
evdev:input:b0003v0D62p9ABC*
 KEYBOARD_KEY_c0051=prog1
 KEYBOARD_KEY_c0052=prog2
 KEYBOARD_KEY_c0053=prog3
 KEYBOARD_KEY_c0054=prog4
```

Then run this and reboot:

```
sudo systemd-hwdb update
```

The keys can now be used in GNOME Settings, under Keyboard > View and Customise Shortcuts >
Custom Shortcuts.

Fedora's own rules name similar keys on other keyboards `macro1` to `macro4`. These do not
work well here: GNOME Settings (GTK 4.24.1) does not know those names, so shortcuts recorded
with them do nothing.

**Undo:** delete the file, run the same command again, and reboot.

## Performance key (F6)

The key lights up white in Performance mode. The light follows the mode, also when it is
changed in GNOME instead of with the key.

**Problem:** Linux recognises the key, but GNOME does nothing with it. Recording it in GNOME
Settings does not work either, because GTK 4.24.1 does not know its name.

**Fix:** a small script that switches to the next GNOME power mode, and a shortcut created
from the terminal. The power mode also changes the laptop's own mode and
[fan speed](power.md#power-modes-and-fans).

1. Save this as `~/.local/bin/cycle-power-mode`:

   ```
   #!/bin/bash
   # Switch to the next GNOME power mode: power-saver, balanced, performance.
   svc=(net.hadess.PowerProfiles /net/hadess/PowerProfiles net.hadess.PowerProfiles ActiveProfile)
   case $(busctl get-property "${svc[@]}") in
       *power-saver*) next=balanced ;;
       *balanced*) next=performance ;;
       *) next=power-saver ;;
   esac
   busctl set-property "${svc[@]}" s "$next" &&
       notify-send -a "Power mode" -e -h string:x-canonical-private-synchronous:power-mode "Power mode" "$next"
   ```

2. Create the shortcut:

   ```
   chmod +x ~/.local/bin/cycle-power-mode
   keys=org.gnome.settings-daemon.plugins.media-keys
   path=/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/power-mode/
   gsettings set $keys.custom-keybinding:$path name 'Power mode'
   gsettings set $keys.custom-keybinding:$path command "$HOME/.local/bin/cycle-power-mode"
   gsettings set $keys.custom-keybinding:$path binding XF86PerformanceMode
   list=$(gsettings get $keys custom-keybindings)
   [ "$list" = "@as []" ] && list="['$path']" || list="${list%]}, '$path']"
   gsettings set $keys custom-keybindings "$list"
   ```

GNOME Settings shows this shortcut as "Disabled", but it works. Do not record the key again
there, or it stops working.

**Undo:** remove "Power mode" from the custom shortcuts in GNOME Settings, and delete the
script.
