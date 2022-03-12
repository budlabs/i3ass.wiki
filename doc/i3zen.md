# i3zen

zentered container, full focus

---


    i3zen     [--width INT] [--height INT] [--xpos|-x INT] [--ypos|-y INT] [--mark|-m MARK] [--workspace|-w WORKSPACE]  
    i3zen     --verbose [--dryrun]   
    i3zen     --help|-h  
    i3zen     --version|-v  

    --verbose                 | Show verbose output on stderr during execution
    --height INT              | height of zen container in percentage         
    -v, --version             | print version info and exit                   
    -h, --help                | print help and exit                           
    -x, --xpos INT            | position of container on the X axis           
    -w, --workspace WORKSPACE | workspace name to use                         
    -y, --ypos INT            | position of container on the X axis           
    --width INT               | height of zen container in percentage         
    --dryrun                  | Don’t execute any commands                    
    -m, --mark MARK           | zen container mark                            

# USAGE

move current window to a "clean" workspace,
put it in a centered, floating tabbed container.

triggering the command on a window that is already
"zen" will move it back to the workspace it came
from.

origin
------

https://www.reddit.com/r/i3wm/comments/6x8ajm/oc_i3zen/  
https://www.reddit.com/r/unixporn/comments/6xbdtk/oci3_i3zen/  
https://gist.github.com/budRich/16765b5468201aa734d0ec1c0870fd0c  

# OPTIONS



## `-w`, `--workspace` WORKSPACE   

If this option is not set the *zen container* will
be created on a vacant workspace (the highest
numbered workspace + 1).

## `-m`, `--mark`      MARK   

If not set the *zen container* will be marked **centerzen**.
If set it will instead be marked MARK when it is created.
This option can be used to create multiple zen containers.
# SEE ALSO
Project site: <https://github.com/budlabs/i3ass>
# CONTACT
File bugs and feature requests at the following URL:  
<https://github.com/budlabs/i3ass>
# AUTHOR
i3zen was written by budRich of budlabs
