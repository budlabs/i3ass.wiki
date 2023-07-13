## NAME
i3gw - a ghost window wrapper for i3wm
## SYNOPSIS
`i3gw MARK`
## OPTIONS
    -h, --help     | print help and exit  
    --verbose      | short description  
    -v, --version  | print messages to stderr  
## USAGE
`i3-msg` has an undocumented function: *open*, 
it creates empty containers, 
or as I call them: ghosts. 
Since these empty containers doesn't contain any windows 
there is no instance/class/title to identify them, 
making it difficult to manage them. 
They do however have a `con_id` 
and I found that the easiest way to keep track of ghosts, is to mark them. 
That is what this script does, 
it creates a ghost, 
get its `con_id` and marks it.

## EXAMPLES

`$ i3gw casper`  

this will create a ghost marked casper, 
you can perform any action you can perform on a regular container.

``` text
$ i3-msg [con_mark=casper] move to workspace 2
$ i3-msg [con_mark=casper] split v
$ i3-msg [con_mark=casper] layout tabbed
$ i3-msg [con_mark=casper] kill
```

the last command (`kill`), destroys the container.
## CONTACT
Send bugs and feature requests to:  
https://github.com/budlabs/i3ass/issues
## COPYRIGHT
Copyright (c) 2017-2023, budRich of budlabs  
SPDX-License-Identifier: MIT
