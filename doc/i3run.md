# `i3run` - Run, Raise or hide windows in i3wm

SYNOPSIS
--------
```text
CRITERIA [OPTIONS] [-- COMMAND]
```

DESCRIPTION
-----------
i3run will try to find a window matching a
criteria. Criteria is specified with one or more
command line options:  
`--class , --instance , --title , --conid ,
--winid`  
All criteria specified must match, if multiple
windows match all criteria one will be chosen at
random.  

Depending on the state of target window different
actions will apply:  


| **target window state**              | **action**
|:-------------------------------------|:------------
| Active and not handled by i3fyra     | send to scratchpad
| Active and handled by i3fyra         | send container to scratchpad
| Handled by i3fyra and hidden         | **show** container
| Not handled by i3fyra and hidden     | **show** window
| Not on current workspace             | goto workspace and focus window
| Not active, not hidden, on workspace | focus window
| Not found                            | execute COMMAND

Hidden in this context,  means that window is on
the scratchpad. Show in this context means,  move
window to current workspace.

With `--nohide` set windows/containers will not
be sent to the scratchpad by **i3run**.  

With `--summon` windows not on current workspace
will be sent to current workspace instead of
switching workspace.

COMMAND is everything after -- , or the argument to `--command`.


OPTIONS
-------

`--instance`|`-i` INSTANCE  
Search for windows with the given INSTANCE

`--summon`|`-s`  
Instead of switching workspace, summon window to
current workspace

`--nohide`|`-g`  
Don't hide window/container if it's active.

`--verbose`  
More stuff is printed to stderr

`--class`|`-c` CLASS  
Search for windows with the given CLASS

`--rename`|`-x` OLD_NAME  
If the search criteria is `--instance`, the
window with instance: *OLDNAME* will get a new
instance name matching the criteria when it is
created (*needs `xdotool`*).

**NB**  
This option will not work reliably when using
multiple search criteria. When you want to do that
instead use:  
`--rename-instance , --rename-class ,
--rename-title` .

```shell
i3run --instance budswin --rename sublime_main -- subl

# when the command above is executed:
# a window with the instance name: "budswin" will be searched for.
# if no window is found the command: "subl" will get executed,
# and when a window with the instance name: "sublime_main" is found,
# the instance name of that window will get renamed to: "budswin"

# the example below, will not work properly:  
i3run --title bud --instance budswin --rename sublime_main -- subl

# it will start like the first example, but if it
# doesnt find the custom instance budswin, it will
# try to search for a window with the TITLE sublime_main

# do this instead:  
i3run --title bud --instance budswin --rename-instance sublime_main -- subl
```


`--title`|`-t` TITLE  
Search for windows with the given TITLE

`--rename-instance` OLD_NAME  
explicitly rename the instance.

`--rename-class` OLD_NAME  
explicitly rename the class.

`--rename-title` OLD_NAME  
explicitly rename the title.

`--conid`|`-n` CON_ID  
Search for windows with the given CON_ID

`--force`|`-f`  
Execute COMMAND (`--command`), even if the window
already exist. But not when hiding a window.

`--FORCE`|`-F`  
Execute COMMAND (`--command`), even if the window
already exist.

`--winid`|`-d` CON_ID  

`--command`|`-e` COMMAND  
the recommended way of launching commands is to
do: `i3run ... -- COMMAND`

Example
-------


``` shell
# with --command:
i3run --instance sublime_text --command 'subl && notify-send "sublime is started"'

# with -- (recomended)
i3run --instance sublime_text -- subl "&&"" notify-send "sublime is started"
```


Notice that you will need to *escape* some shell
builtins that effect the commandline (`&&`, `;`,
`&`, `|`, `||` ...) in the second example.

`--mouse`|`-m`  
The window will be placed on the location of the
mouse cursor when it is created or shown. (*needs
`xdotool`*)  

`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


ENVIRONMENT
-----------

`I3RUN_BOTTOM_GAP`  
Distance from the bottom edge of the screen to
show floating windows. This only has effect When
`--mouse` option is used and the window needs to
be autoadjusted not to be rendered *outisde* the
workspace with the mouse cursor on.

defaults to: 10

`I3RUN_TOP_GAP`  

defaults to: 10

`I3RUN_LEFT_GAP`  

defaults to: 10

`I3RUN_RIGHT_GAP`  

defaults to: 10

DEPENDENCIES
------------
`bash`
`gawk`
`i3list`
`i3get`
`i3var`
`xdotool`
`i3fyra`
`i3`
