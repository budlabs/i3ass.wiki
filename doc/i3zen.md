# `i3zen` - zentered container, full focus

SYNOPSIS
--------
```text
i3zen [--width INT] [--height INT] [--xpos|-x INT] [--ypos|-y INT] [--mark|-m MARK] [--workspace|-w WORKSPACE]
i3zen --verbose [--dryrun]
i3zen --help|-h
i3zen --version|-v
```

DESCRIPTION
-----------
move current window to a "clean" workspace, put
it in a centered, floating tabbed container.

triggering the command on a window that is
already "zen" will move it back to the workspace
it came from.

origin
------



https://www.reddit.com/r/i3wm/comments/6x8ajm/oc_i3zen/  

https://www.reddit.com/r/unixporn/comments/6xbdtk/oci3_i3zen/  
https://gist.github.com/budRich/16765b5468201aa734d0ec1c0870fd0c  


OPTIONS
-------

`--width` INT  
Sets the width of the zen container to INT
percent of the workspace width when it is created.

`--height` INT  
Sets the height of the zen container to INT
percent of the workspace height when it is
created.

`--xpos`|`-x` INT  
If set the zen container will be placed at INT
pixels to the right of the left edge of the
workspace instead of the center when it is
created. If INT is negative, it will be placed INT
pixels to the left of the right edge.

`--ypos`|`-y` INT  
If set the zen container will be placed at INT
pixels to the below the top edge of the workspace
instead of the center when it is created. If INT
is negative, it will be placed INT pixels to above
of the bottom edge.

`--mark`|`-m` MARK  
If not set the *zen container* will be marked
**centerzen**. If set it will instead be marked
MARK when it is created. This option can be used
to create multiple zen containers.

`--workspace`|`-w` WORKSPACE  
If this option is not set the *zen container*
will be created on a vacant workspace (the highest
numbered workspace + 1).

`--verbose`  
Show verbose output on stderr during execution

`--dryrun`  
Don't execute any commands

`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


ENVIRONMENT
-----------

`XDG_RUNTIME_DIR`  

defaults to: /tmp

`I3_KING_PID_FILE`  

defaults to: $XDG_RUNTIME_DIR/i3ass/i3king.pid

DEPENDENCIES
------------
`bash`
`i3list`
`i3var`
`i3king`
