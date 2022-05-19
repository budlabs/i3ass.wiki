## NAME
i3menu - Adds more features to rofi when used in i3wm
## SYNOPSIS
    i3menu     [--theme THEME] [--layout|-a LAYOUT] [--include|-i INCLUDESTRING] [--top|-t TOP] [--xpos|-x INT] [--xoffset INT] [--ypos|-y INT] [--yoffset INT] [--width|-w INT] [--options|-o OPTIONS] [--prompt|-p PROMPT]  [--filter|-f FILTER] [--show MODE] [--modi MODI] [--target TARGET] [--orientation ORIENTATION] [--anchor INT] [--height INT] [--fallback FALLBACK] [--no-auto-position] 
    i3menu     [--verbose] [--dryrun] 
    i3menu     [--list-directory DIRECTORY] 
    i3menu     --help|-h
    i3menu     --version|-v
## OPTIONS
    --anchor               INT           | Sets the "*anchor*" point of the menu.  
    --dryrun                             | Do not execute any i3-msg commands  
    --fallback             FALLBACK      | DEPRECATED
    -f, --filter           FILTER        | Sets initial inputbox text
    --height               INT           | Overrides the calculated height of the menu.  
    -h, --help                           | print help and exit  
    -i, --include          INCLUDESTRING | combination of p e l  
    -a, --layout           LAYOUT        | mouse, window, titlebar, tab, A, B, C, D  
    --list-directory       DIRECTORY     | content of DIRECTORY will be list  
    --modi                 MODI          | set rofi -modi option 
    --no-auto-position                   | don't autoposition menu if its outside the workspace  
    -o, --options          OPTIONS       | extra rofi options  
    --orientation          ORIENTATION   | vertical\|horizontal  
    -p, --prompt           PROMPT        | Sets the prompt of the menu to PROMPT 
    --show                 MODE          | short hand for the rofi option `-show`  
    --target               TARGET        | target window, passed to i3list  
    --theme                THEME         | change appearance of the menu  
    -t, --top              TOP           | put TOP at the top of the list  
    --verbose                            | Print additional information to STDERR 
    -v, --version                        | print version info and exit  
    -w, --width            INT           | Changes the width of the menu  
    --xoffset              INT           | offsets the menu on the x axis  
    -x, --xpos             INT           | absolute X position of the menu  
    --yoffset              INT           | offsets the menu on the y axis   
    -y, --ypos             INT           | absolute Y position of the menu  
### --anchor               INT           

The default is **1**. **1** means the top left
corner, **9** means the bottom right corner.
Corner in this context doesn't refer to the
corners of the screen, but the corners of the
menu. If the anchor is *top left* (**1**), the
menu will *grow* from that point.

### --fallback             FALLBACK      

The functionality has been removed.

### -i, --include          INCLUDESTRING 

INCLUDESTRING can be set to force which elements of the menu to include.
INCLUDESTRING can be one or more of the following character:  

| char | element  |
|:-----|:---------|
|**p** | prompt   |
|**e** | entrybox |
|**l** | list     |

`echo "list" | i3menu --include le --prompt "enter a value: "`  
The command above will result in a menu without the **prompt** element.  

`i3menu --include pe --prompt "enter a value: "`  
The command above will result in a menu without a **list** element. (just an inputbox).  

It's also worth mentioning that **i3menu** adapts to the objects it knows before creating the menu. This means that if no input stream (list) exist, no list element will be included, the same goes for the prompt.  

### -a, --layout           LAYOUT        

This is where **i3menu** differs the most from normal **rofi** behavior and is the only option that truly depends on `i3`, `i3list` (and **i3fyra** if the value is A|B|C|D). If this option is not set, the menu will default to a single line (*dmenu like*) menu at the top of the screen. If however a value to this option is one of the following:  

- mouse       
  At the mouse position (requires `xdotool`)

- window      
  The currently active window.

- titlebar    
  The titlebar of the currently active window.

- tab         
  The tab (or titlebar if it isn't tabbed) of the currently active window.

- A,B,C or D  
  The **i3fyra** container of the same name if it is visible. If target container isn't visible the menu will be displayed at the default location.


titlebar and tab LAYOUT will be displayed as a single line (*dmenu like*) menu, and the other LAYOUTS will be of vertical (*combobox*) layout with the prompt and entrybox above the list.  

The position of the menu can be further manipulated by using `--xpos`,`--ypos`,`--width`,`--height`,`--orientation`,`--include`.  

`$ echo "list" | i3menu --prompt "select: " --layout window --xpos -50 --ypos 30`  
The command above would create a menu with the same size and position as the current window, but place it 50px to the left of the window, and 30px below the *lower* of the window.

### --list-directory       DIRECTORY     

This option will list filenames in DIRECORY. The
selected item will be returned with the full path.

### --modi                 MODI          

This is a short hand for the **rofi** option `-modi`. So instead of doing this:  
`$ i3menu -o '-modi run,drun -show run'` , you can do this:  
`$ i3menu --modi run,drun --show run`

### -o, --options          OPTIONS       

The argument is a string of aditional options to pass to **rofi**.  

`$ i3menu --prompt "Enter val: " --options '-matching regex'`  
will result in a call to rofi looking something like this:  
`rofi -p "Enter val: " -matching regex -dmenu`

Note that the **rofi** options: `-p, -filter, -show, -modi` *could be* entered to as arguments to `i3menu --options`, but it is recommended to use: `--prompt`, `--filter`, `--show` and `--modi` instead, since this will make i3menu optimize the layout better.

### --orientation          ORIENTATION   

This forces the layout of the menu to be either vertical or horizontal. If `--layout` is set to **window**, the layout will always be `vertical`.


### --target               TARGET        

TARGET is a string containing additional options passed to **i3list**.
This can be used to change the target window when `--layout` is set to:
`window`,`titlebar` or `tab`.

### --theme                THEME         

If a **.rasi** file with same name as THEME exist in `I3MENU_DIR/themes`, it's content will get appended to theme file before showing the menu.  

`$ echo "list" | i3menu --theme red`  
this will use the the file: `I3MENU_DIR/themes/red.rasi`

If no matching themefile is found, `I3MENU_DIR/themes/default.rasi` will be used 
(and created if it doesn't exist).

### -t, --top              TOP           

If TOP is set, the input stream (LIST) will get matched against TOP.
Lines in LIST with an exact MATCH of those in TOP will get moved to the TOP of LIST before the menu is created.

`$ printf '%s\n' one two three four | i3menu --top "$(printf '%s\n' two four)"`  

will result in a list looking like this:  
`two four one three`

### -w, --width            INT           

If the argument to `--width` ends with a `%`
character the width will be that many percentages
of the screenwidth. Without `%` absolute width in
pixels will be set.

### --xoffset              INT           

If `--layout` is set to `window` and `--xpos`
is set to `-50`, the menu will be placed 50 pixels
to the left of the active window but have the same
dimensions as the window.

## USAGE

`i3menu` wraps the options i use the most with `rofi` 
and make it easy to set different color schemes
and positions for the menu.  

Every line in `stdin` will be displayed as a menu item. 
The order will be the same as entered if not `--top` is set.  

The foundation for the appearance of the menus are the themefiles 
**i3menu.rasi**,**themevars.rasi**, found in I3MENU_DIR (defaults to $XDG_CONFIG_HOME/i3menu), but depending on the options 
passed to `i3menu` certain values of the themefiles 
will get overwritten.  


# ENVIRONMENT

## I3MENU_DIR

Path to config directory.
## CONTACT
Send bugs and feature requests to:  
https://github.com/budlabs/i3ass/issues
## COPYRIGHT
Copyright (c) 2018-2022, budRich of budlabs  
SPDX-License-Identifier: MIT
