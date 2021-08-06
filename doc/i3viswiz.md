# `i3viswiz` - Professional window focus for i3wm

SYNOPSIS
--------
```text
i3viswiz [--gap|-g GAPSIZE] DIRECTION 
i3viswiz --title|-t       [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f] 
i3viswiz --instance|-i    [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f]
i3viswiz --class|-c       [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f]
i3viswiz --titleformat|-o [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f]
i3viswiz --winid|-d       [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f]
i3viswiz --parent|-p      [--gap|-g GAPSIZE] [DIRECTION|TARGET] [--focus|-f]
i3viswiz [--json JSON] [--debug VARLIST] [--debug-format FORMAT] [--verbose]
i3viswiz --help|-h
i3viswiz --version|-v
```

DESCRIPTION
-----------
`i3viswiz` either prints a list of the currently
visible tiled windows to `stdout` or shifts the
focus depending on the arguments.  

If a *DIRECTION* (left|right|up|down) is passed,
`i3wizvis` will shift the focus to the window
closest in the given *DIRECTION*, or warp focus if
there are no windows in the given direction.


OPTIONS
-------

`--gap`|`-g` TARGET  
Set GAPSIZE (defaults to 5). GAPSIZE is the
distance in pixels from the current window where
new focus will be searched.  

`--title`|`-t`  
If **TARGET** matches the **TITLE** of a visible
window, that windows  **CON_ID** will get printed
to `stdout`. If no **TARGET** is specified, a list
of all tiled windows will get printed with 
**TITLE** as the last field of each row.

`--focus`|`-f`  
When used in conjunction with: `--titleformat`,
`--title`, `--class`, `--instance`, `--winid` or
`--parent`. The **CON_ID** of **TARGET** window
will get focused if it is visible.

`--instance`|`-i`  
If **TARGET** matches the **INSTANCE** of a
visible window, that windows  **CON_ID** will get
printed to `stdout`. If no **TARGET** is
specified, a list of all tiled windows will get
printed with  **INSTANCE** as the last field of
each row.

`--class`|`-c`  
If **TARGET** matches the **CLASS** of a visible
window, that windows  **CON_ID** will get printed
to `stdout`. If no **TARGET** is specified, a list
of all tiled windows will get printed with 
**CLASS** as the last field of each row.

`--titleformat`|`-o`  
If **TARGET** matches the **TITLE_FORMAT** of a
visible window, that windows  **CON_ID** will get
printed to `stdout`. If no **TARGET** is
specified, a list of all tiled windows will get
printed with  **TITLE_FORMAT** as the last field
of each row.

`--winid`|`-d`  
If **TARGET** matches the **WIN_ID** of a visible
window, that windows  **CON_ID** will get printed
to `stdout`. If no **TARGET** is specified, a list
of all tiled windows will get printed with 
**WIN_ID** as the last field of each row.


`--parent`|`-p`  
If **TARGET** matches the **PARENT** of a visible
window, that windows  **CON_ID** will get printed
to `stdout`. If no **TARGET** is specified, a list
of all tiled windows will get printed with 
**PARENT** as the last field of each row.

`--json` JSON  
use JSON instead of output from  `i3-msg -t
get_tree`

`--debug` VARLIST  
VARLIST is used to determine what to output. By
default the value of VARLIST is: `LIST` .
Available units are:  

```text
wall         | none|(up|left|down|right-)(workspace|area)
trgcon       | container id of the window to be focused
trgpar       | name of i3fyra container target container is located in
gap          | internal gap value used
sw           | active workspace width
sh           | active workspace height
sx           | active workspace x position
sy           | active workspace y position
aw           | active window width
ah           | active window height
ax           | active window x position
ay           | active window y position
trgx         | target windows x position
trgy         | target windows y position
grouplayout  | active windows parent container layout (tabbed|splitv|splith|stacked)
groupid      | active windows parent container ID
grouppos     | active windows position relative to its sibling containers
groupsize    | number of child containers in active windows parent container
firstingroup | container ID of the first child in active windows parent container
lastingroup  | container ID of the last child in active windows parent container
LIST         | prints a table with all visible windows
ALL          | all the above combined
```


Multiple units can be used if comma separated.

Example:  
```text
$ i3viswiz --instance u --debug gap,wall,grouppos
gap=5 wall=up-area grouppos=1 
```


`--debug-format` FORMAT  
The default value of FORMAT is "%k=%v ".  `%k` is
translated to the key/unit name, and `%v` to the
value.  

Example:  
```text
$ i3viswiz --instance u --debug gap,wall,grouppos --debug-format "%v\n"
5
up-area
1 
```


`--verbose`  
If set, more stuff gets printed to **STDERR**
during the execution of the script.

Example:  
```text
$ i3viswiz --instance u --debug gap --verbose 

---i3viswiz start---
gap=5 
f cleanup()
---i3viswiz done: 14ms---
```


`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


EXAMPLES
--------
replace the normal i3 focus keybindings with
viswiz like this:

``` text
Normal binding:
bindsym Mod4+Shift+Left   focus left

Wizzy binding:
bindsym Mod4+Left   exec --no-startup-id i3viswiz left
```


example output:  
```text
$ i3viswiz --instance

* 94475856575600 ws: 1 x: 0     y: 0     w: 1558  h: 410   | termsmall
- 94475856763248 ws: 1 x: 1558  y: 0     w: 362   h: 272   | gl
- 94475856286352 ws: 1 x: 0     y: 410   w: 1558  h: 643   | sublime_main
- 94475856449344 ws: 1 x: 1558  y: 272   w: 362   h: 781   | thunar-lna
```


If `--class` , `--instance`, `--title`,
`--titleformat`, `--winid` or `--parent` is used
together with a DIRECTION or no argument. i3viswiz
will print this output, with the type in the last
column of the table (class in the example above).  

If argument is present and not a DIRECTION option
will be a criteria and the argument the search
string.  

Assuming the same scenario as the example above,
the following command:  
`$ i3viswiz --instance termsmall`  
will output the container_id (`94475856575600`).  
If now window is matching output will be blank.  

**focus wrapping**  

if the setting "focus_wrapping" is set to
"workspace" in the i3config. i3viswiz will wrap
the focus only inside the currenttly focused
workspace instead of the whole work area (other
monitors).

The setting has to be present in the active
config before the first i3viswiz invokation.

To force this behavior otherwise, issue the
following command:  
`i3var set focus_wrap workspace`

Or to disable it:  
`i3var set focus_wrap normal`

DEPENDENCIES
------------
`bash`
`gawk`
`i3`
