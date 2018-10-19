# **i3get** - Boilerplate and template maker for bash scripts

#### \[ [about](#about) \] \[ [usage](#usage) \] 

# about
Search for `CRITERIA` in the output of `i3-msg -t get_tree`,  return desired information. If no arguments are passed.  `con_id` of acitve window is returned. If there is more then one criterion, all of them must be true to get results.

# usage

```shell
i3get --help|-h  
i3get --version|-v  
i3get [--class|-c CLASS] [--instance|-i INSTANCE] [--title|-t TITLE] [--conid|-n CON_ID] [--winid|-d WIN_ID] [--mark|-m MARK] [--titleformat|-o TITLE_FORMAT] [--active|-a] [--synk|-y] [--print|-r OUTPUT]        

```

`--active`|`-a`   
Currently active window (default)


`--class`|`-c` CLASS  
Search for windows with the given class


`--conid`|`-n` CON_ID  
Search for windows with the given con_id


`--help`|`-h`   
Show help and exit.


`--instance`|`-i` INSTANCE  
Search for windows with the given instance


`--mark`|`-m` MARK  
Search for windows with the given mark


`--title`|`-t` TITLE  
Search for windows with title.


`--titleformat`|`-o` TITLE_FORMAT  
Search for windows with the given titleformat


`--version`|`-v`   
Show version and exit


`--winid`|`-d` WIN_ID  
Search for windows with the given window id


