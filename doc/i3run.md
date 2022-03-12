# i3run

Run, Raise or hide windows in i3wm

---


    i3run --instance|-i INSTANCE  [--hide] [--summon|-s] [--nohide|-g] [--verbose]  
    i3run --class|-c    CLASS     [--hide] [--rename|-x OLD_NAME]   
    i3run --title|-t    TITLE     [--hide] [--rename-instance OLD_NAME] [--rename-class OLD_NAME] [--rename-title OLD_NAME]  
    i3run --conid|-n    CON_ID    [--hide] [--force|-f] [--FORCE|-F]   
    i3run --winid|-d    WIN_ID    [--hide] [--command|-e COMMAND] [--mouse|-m]  
    i3run --help|-h  
    i3run --version|-v  

    -n, --conid CON_ID         | Search for windows with the given CON_ID                                                    
    --verbose                  | More stuff is printed to stderr                                                             
    -g, --nohide               | Don’t hide window/container if it’s active.                                                 
    -i, --instance INSTANCE    | Search for windows with the given INSTANCE                                                  
    -m, --mouse                | windows will be summoned to the mouse cursor                                                
    --rename-class OLD_NAME    | explicitly rename the class.                                                                
    -c, --class CLASS          | Search for windows with the given CLASS                                                     
    -d, --winid CON_ID         | Search for windows with CON_ID                                                              
    -v, --version              | print version info and exit                                                                 
    -h, --help                 | print help and exit                                                                         
    -e, --command COMMAND      | execute COMMAND if window is not found                                                      
    -F, --FORCE                | Execute COMMAND (--command), even if the window already exist.                              
    --rename-title OLD_NAME    | explicitly rename the title.                                                                
    --rename-instance OLD_NAME | explicitly rename the instance.                                                             
    -x, --rename OLD_NAME      | rename window properties on creation                                                        
    --hide                     | always send target window to the scratchpad                                                 
    -t, --title TITLE          | Search for windows with the given TITLE                                                     
    -s, --summon               | summon window instead of switching workspace focus                                          
    -f, --force                | Execute COMMAND (--command), even if the window already exist. But not when hiding a window.

# USAGE


i3run will try to find a window matching a criteria.
Criteria is specified with one or more command line options:  
`--class , --instance , --title , --conid , --winid`  
All criteria specified must match, if multiple windows
match all criteria one will be chosen at random.  

Depending on the state of target window different actions will apply:  

    Active and not handled by i3fyra     | send to scratchpad
    Active and handled by i3fyra         | send container to scratchpad
    Handled by i3fyra and hidden         | **show** container
    Not handled by i3fyra and hidden     | **show** window
    Not on current workspace             | goto workspace and focus window
    Not active, not hidden, on workspace | focus window
    Not found                            | execute COMMAND

Hidden in this context,  means that window is on
the scratchpad. Show in this context means,  move
window to current workspace.

With `--nohide` set windows/containers will not be
sent to the scratchpad by **i3run**.  

With `--summon` windows not on current workspace
will be sent to current workspace instead of switching
workspace.

COMMAND is everything after -- , or the argument to `--command`.  

If COMMAND doesn't result in a window that matches the criteria
**i3run** will *get stuck* waiting for such a window, and it can
lead to undesired behavior.  
Don't do this: `i3run --class Google-chrome -- firefox`


# OPTIONS



## `-e`, `--command`         COMMAND   

**Example**

``` shell
# with --command:
i3run --instance sublime_text --command 'subl && notify-send "sublime is started"'

# with -- (recomended)
i3run --instance sublime_text -- subl "&&"" notify-send "sublime is started"
```

Notice that you will need to *escape* some shell
builtins that effect the commandline (`&&`, `;`,
`&`, `|`, `||` ...) in the second example.

## `-x`, `--rename`          OLD_NAME   

If the search criteria is `--instance`, the window
with instance: *OLDNAME* will get a new instance
name matching the criteria when it is created
(*needs `xdotool`*).

**NB**  
This option will not work reliably when using multiple
search criteria. When you want to do that instead use:  
`--rename-instance , --rename-class , --rename-title` .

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


# ENVIRONMENT

## I3RUN\_BOTTOM\_GAP
## I3RUN\_RIGHT\_GAP
## I3RUN\_LEFT\_GAP
## I3RUN\_TOP\_GAP

Distance from the screen edge to
show floating windows. This only has effect When
`--mouse` option is used and the window needs to
be autoadjusted not to be rendered *outisde* the
workspace.
# SEE ALSO
Project site: <https://github.com/budlabs/i3ass>

# CONTACT
File bugs and feature requests at the following URL:  
<https://github.com/budlabs/i3ass/issues>

# AUTHOR
i3Kornhe was written by budRich of budlabs
