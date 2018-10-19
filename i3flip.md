# **i3flip** - tabswitching done right

#### \[ [about](#about) \] \[ [usage](#usage) \] 

# about
`i3flip` switch containers without leaving the parent. Perfect for tabbed or stacked layout, but works on all layouts. If direction is `next` (or `n`) and the active container is the last, the first container will be activated.  

**DIRECTION** can be either *prev* or *next*, which can be defined with different words:  

**next**|right|down|n|r|d  
**prev**|left|up|p|l|u  




# addtitional-info

EXAMPLE
-------

Put these keybinding definitions in the i3 config.  

`~/.config/i3/config`:  
``` text
bindsym Mod4+Tab         exec --no-startup-id i3flip next
bindsym Mod4+Shift+Tab   exec --no-startup-id i3flip prev
```

Mod4/Super/Windows+Tab will switch to the next tab.

# usage

```shell
i3flip --help|-h  
i3flip --version|-v  
i3flip [--move|-m] DIRECTION  

```

`--help`|`-h`   
Show help and exit.


`--version`|`-v`   
Show version and exit


