# i3get

short description of the script

---

usage: i3get [OPTIONS]

    --verbose                      | print messages to stderr                            
    -n, --conid CON_ID             | target windows with CON_ID                          
    -i, --instance INSTANCE        | target windows with INSTANCE                        
    --print-format FORMAT_STRING   | %v is value, %k is name. default: ‘%v\n’            
    --type TYPE                    | match TYPE against window_type                      
    -o, --titleformat TITLE_FORMAT | match TITLEFORMAT against titleformat               
    --json TREE                    | Use TREE instead of the output of i3-msg -t get_tree
    -r, --print OUTPUT             | what to print. defaults to ‘n’                      
    -y, --synk                     | block script till window exist.                     
    --role ROLE                    | match ROLE against window_role                      
    -c, --class CLASS              | target windows with CLASS                           
    --winid WIN_ID                 | target windows with WIN_ID                          
    -v, --version                  | print version info and exit                         
    -h, --help                     | print help and exit                                 
    -d, --id WIN_ID                | target windows with WIN_ID                          
    -t, --title TITLE              | target windows with TITLE                           
    -m, --mark MARK                | target containers with MARK                         

# USAGE

Search for `CRITERIA` in the output of `i3-msg -t get_tree`,
return desired information.
If no arguments are passed,
`con_id` of active window is returned.
If there is more then one criterion,
all of them must be true to get results.

# EXAMPLES

search for window with instance name sublime_text. 
Request workspace, title and floating state.  

``` shell
$ i3get --instance sublime_text --print wtf 
1
~/src/bash/i3ass/i3get (i3ass) - Sublime Text
user_off
```

# OPTIONS



## `-r`, `--print`       OUTPUT   

*OUTPUT* can be one or more of the following 
characters:   

|character | print            | return
|:---------|:-----------------|:------
|`t`       | title            | string
|`c`       | class            | string
|`i`       | instance         | string
|`d`       | Window ID        | INT
|`n`       | Con_Id (default) | INT
|`m`       | mark             | JSON list
|`w`       | workspace number | INT
|`W`       | workspace name   | STRING
|`a`       | is active        | true or false
|`f`       | floating state   | string
|`o`       | title format     | string
|`e`       | fullscreen       | 1 or 0
|`s`       | sticky           | true or false
|`u`       | urgent           | true or false
|`y`       | window_type      | string
|`r`       | window_role      | string

Each character in OUTPUT will be tested and the
return value will be printed on a new line. If no
value is found, `--i3get could not find:
CHARACTER` will get printed.

In the example below, the target window did not have a mark:  

```
$ i3get -r tfcmw
/dev/pts/9
user_off
URxvt
--i3get could not find: m
1
```
# SEE ALSO
Project site: <https://github.com/budlabs/i3ass>

# CONTACT
File bugs and feature requests at the following URL:  
<https://github.com/budlabs/i3ass/issues>

# AUTHOR
i3get was written by budRich of budlabs
