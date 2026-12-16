# Tmux

### 1. [Terminal Multiplexer installation](#1-terminal-multiplexer-installation)
```bash
$ sudo apt install tmux
```

### 2. [Common commands](#common-commands)
A lot of commands, easiest would be to check cheatsheet at https://tmuxcheatsheet.com/ .

<details>
<summary> Sessions </summary>
<img alt="merge_rebase" src="../assets/tmux_sessions.png" />
</details>

### 3. [Creating own configuration file](#creating-own-configuration-file)
Configuration is read from ```~/.tmux.conf``` or ```~/config/tmux/tmux.conf```. <br/>
After the file was created and edited accordingly, reload the current configuration via:
```bash
$ tmux source-file ~/.tmux.conf
```

### 4 [Example of conf file](#example-of-conf-file)
```tmux
```
## References Used
- https://tmuxcheatsheet.com/
- https://tmux.app/config/