# i3Kornhe

short description of the script

---


    i3Kornhe     DIRECTION [--verbose] [--array ARRAY] [--json JSON]  
    i3Kornhe     move [--speed|-p SPEED] [DIRECTION]  
    i3Kornhe     size [--speed|-p SPEED] [DIRECTION]  
    i3Kornhe     1-9 [--margin INT] [--oneshot]  
    i3Kornhe     --help|-h  
    i3Kornhe     --version|-v  
    i3Kornhe     x  

    --verbose         | louder output                                    
    --array ARRAY     | use ARRAY instead of output of i3list            
    -p, --speed SPEED | set step SPEED in pixels                         
    --json JSON       | use ARRAY instead of output of i3-msg -t get_tree
    -v, --version     | print version info and exit                      
    -h, --help        | print help and exit                              
    --oneshot x       | automatically exit sizemove mode after action    
    --margin INT      | Defaults to 5 if not set                         

# USAGE

i3Kornhe provides an alternative way to move and
resize windows in **i3**. It has some more
functions then the defaults and is more
streamlined. Resizing floating windows is done by
first selecting a corner of the window, and then
moving that corner.

# OPTIONS



## `--margin`        INT   

This is only used when
moving a window and the direction is a number.
INT is the number of pixels from the screen
edge the window will be positioned at.

The default value is 5 and it applies to all
margins of the screen.


# ENVIRONMENT

## I3\_KORNHE\_FIFO\_FILE  

File that commands will be sent to.
Defaults to: XDG\_RUNTIME\_DIR/i3ass/i3Kornhe.fifo
# SEE ALSO
Project site: <https://github.com/budlabs/i3ass>

# CONTACT
File bugs and feature requests at the following URL:  
<https://github.com/budlabs/i3ass/issues>

# AUTHOR
i3Kornhe was written by budRich of budlabs
