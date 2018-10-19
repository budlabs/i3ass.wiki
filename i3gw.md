# **i3gw** - a ghost window wrapper for i3wm

#### \[ [about](#about) \] \[ [usage](#usage) \] 

# about
`i3-msg` has an undocumented function: *open*, it creates empty containers, or as I call them: ghosts. Since these empty containers doesn't contain any windows there is no instance/class/title to identify them, making it difficult to manage them. They do however have a `con_id` and I found that the easiest way to keep track of ghosts is to mark them. That is what this script does, it creates a ghost, get its `con_id` and marks it.

# usage

```shell
i3gw --help|-h  
i3gw --version|-v  
i3gw MARK  

```

`--help`|`-h`   
Show help and exit.


`--version`|`-v` MARK  
Show version and exit


