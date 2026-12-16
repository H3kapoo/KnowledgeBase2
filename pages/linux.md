# Linux
### 1. [Change file permissions](#change-file-permissions)
```r - readable```
```w - writeable```
```x - executable```

```bash
$ chmod +x/+r+/+w/-x/-w/-r <file-path>
```
Most common use is to make a shell file executable:
```bash
$ chmod +x <file-path>
```

### 2. [Grep for processes](#grep-for-processes)
Can use ```man ps``` for more details on the command.
```bash
$ ps -ef | grep program_name_or_string
```

### 3. [Fastfetch](#fastfetch)
Alternative to the old deprecated ```neofetch```. Install via:
```bash
$ sudo apt install neofetch
```
<details>
<summary> Open for showcase </summary>
<img alt="fastfetch" src="../assets/fastfetch.png"/>
</details>

### 4. [Update & Upgrade](#update--upgrade)
On Ubuntu based distros one can update and then upgrade packages to get newer versions of those if available. <br/>
```sudo apt update``` updates the list of available packages and their versions but it doesn't install them. <br/>
```sudo apt upgrade``` does upgrade the packages that have new versions as a consequence of the previous update command.
```bash
$ sudo apt update && sudo apt upgrade
```
There's also ```sudo apt autoremove``` that automatically removes dependencies (libraries for example) no longer needed by currently installed software.

### 5. [Source Repositories](#source-repositories)
The distro needs to know from where it can download software or updates when doing ```apt install`` and repositories help with that.

Removing one we don't need anymore (the ```brave``` one for example):
```bash
# We search for the "brave" keyword in the hardcoded apt path. Optionally redirect erros to dev/null
$ grep -Rni "brave" /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```
We will get a list of key pair results, remove the keys:
```bash
# Possible output
etc/apt/sources.list.d/brave-browser-release.list:1:deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg] https://brave-browser-release-s3.brave.com/ stable main
```

```bash
$ sudo rm -f /etc/apt/sources.list.d/brave-browser-release.list
```

### 6. [Search APT/Snap for packages](#search-apt-for-packages)
```bash
$ apt-cache search <keyword-here>
```
Or via Snap:
```bash
$ snap find <keyword-here>
```

### 7. [Open images from terminal](#open-images-from-terminal)
```feh``` command can be used. ```ESC``` or ```q``` to quit.
```bash
$ sudo apt install feh
```
```bash
$ feh <image-path/folder-path>
```

### 8. [Find files](#find-files)
```find``` command can be used for this:

Find single file by exact name. Redirect errors to /dev/null (optional):
```bash
$ find <path> -name "name-of-file" 2>/dev/null
```

Find file by partial name, case insensitive, rexeg syntax:
```bash
$ find <path> -iname "*name*pdf" 2>/dev/null
```

Execute a command on each match:
```bash
$ find <path> -iname "linux.md" 2>/dev/null -exec grep -Hi feh {} \;

# -H <- print the file name then then the matching line
# -u <- ignore the case when searching
# {} <- placeholder for a 'find' match
# \; <- marks the end of the exec command
```

Find files by type:
```bash
$ find <path> -type f -name "my-reguar-file"

# f <- regular file
# l <- symbolic link
# d <- directory
# s <- socket
# p <- named pipe
```

List all directories in a path, but do not go deeper than 1 level (optional):
```bash
$ find <path> -maxdepth 1  -type d
```

Find empty files:
```bash
$ find <path> -type f -empty
```

Find files that haven't been modified in the past 30 days (30*24h hours):
```bash
$ find <path> -type f -mtime +30
```

Reverse of that, find files that have been modified in the past 30 days:
```bash
$ find <path> -type f -mtime -30
# The minus sign is the only difference
```

Search a path:
```bash
$ find <base_path> -type d -name "some-dir-name" -ipath "*somewhere/here*"
```

### 9. [Screenshots](#screenshots)
The default screenshot app on ubuntu based distros names file very poorly. <br/>
```flameshot``` is one good alternative:
```bash
$ sudo apt install flameshot
```

You can either run it from the ```.desktop``` in the app drawer or via CLI (GNOME only):
```bash
$ gtk-launch org.flameshot.Flameshot
```
<br/>

> **_NOTE_**: The desktop entry ```org.flameshot.Flameshot``` was found via:
```bash
$ find / -iname "*flameshot.desktop" 2>/dev/null
```

To make ```flameshot``` not ask each time where to save the file on Ctrl+S, you can check
```use fixed path for screenshots to save``` option in the configuration GUI.

### 10. [Custom key bindings](#custom-key-bindings)
Going back to ```flameshot```, to make this program the default for capturing the screen
when pressing ```PrtSc``` we need to clear the existing entry for that key and add a new one. <br/>
For GNOME based distros:
```bash
# Clear existing binding
$ gsettings set org.gnome.settings-daemon.plugins.media-keys screenshot '[]'

# Create new custom bind point at 'custom0'
$ gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"

# Configure custom bind with name:
$ gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"

# Command:
$ gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command '/usr/bin/flameshot gui'

# Shortcut to trigger:
$ gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding 'Print'
```

To list existing custom binds:
```bash
$ gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```
## References Used
- https://askubuntu.com/questions/94102/what-is-the-difference-between-apt-get-update-and-upgrade
- https://unix.stackexchange.com/questions/35333/what-is-the-fastest-way-to-view-images-from-the-terminal
- https://www.redhat.com/en/blog/linux-find-command
- https://randomblog.hu/setting-flameshot-as-the-default-screenshot-app-in-ubuntu/