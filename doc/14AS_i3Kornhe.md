# `i3Kornhe` - move and resize windows gracefully

SYNOPSIS
--------
```text
i3Kornhe DIRECTION [--verbose] [--array ARRAY] [--json JSON]
i3Kornhe move [--speed|-p SPEED] [DIRECTION]
i3Kornhe size [--speed|-p SPEED] [DIRECTION]
i3Kornhe 1-9 [--margin INT] [--margin-top INT] [--margin-bottom INT] [--margin-left INT] [--margin-right INT]
i3Kornhe x
i3Kornhe --help|-h
i3Kornhe --version|-v
```

DESCRIPTION
-----------
i3Kornhe provides an alternative way to move and
resize windows in **i3**. It has some more
functions then the defaults and is more
streamlined. Resizing floating windows is done by
first selecting a corner of the window, and then
moving that corner. See the wiki or the manpage
for details and how to add the required mode in
the i3 config file that is needed to use
**i3Kornhe**.



OPTIONS
-------

`--verbose`  

`--array` ARRAY  

`--json` JSON  

`--speed`|`-p` SPEED  
Sets speed or distance in pixels to use when
moving and resizing the windows.

`--margin` INT  

`--margin-top` INT  
Override the top-margin value. Defaults to the
value of `--margin` (which is 5)


`--margin-bottom` INT  
Override the bottom-margin value. Defaults to the
value of `--margin` (which is 5)

`--margin-left` INT  
Override the left-margin value. Defaults to the
value of `--margin` (which is 5)

`--margin-right` INT  
Override the right-margin value. Defaults to the
value of `--margin` (which is 5)

`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


DEPENDENCIES
------------
`bash`
`gawk`
`i3`
`i3list`
`i3var`
