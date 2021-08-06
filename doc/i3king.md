# `i3king` - window ruler

SYNOPSIS
--------
```text
i3king [--config|-c FILE] [--no-apply] [--no-restart]
i3king --apply|-a [--config|-c FILE]
i3king --json JSON [--verbose] [--dryrun] [--log FILE]
i3king --help|-h
i3king --version|-v
```

DESCRIPTION
-----------
i3king will match all **new** windows against the
rules defined in **I3_KING_RULE_FILE**
(*`~/.config/i3king/rules`*). If a rule matches
the created window, the command associated with
the rule will get passed to `i3-msg`.

The criterias a window can get matched against
are  
- **class**

- **instance**

- **title**

- **window_type**


It is also possible to use **GLOBAL** rules which
will match any windows. But each global rules can
have a **black**list with windows that will not
trigger that rule.

A variant of the GLOBAL rule is **DEFAULT**
rules, which works exactly like GLOBAL rules,
except they only get triggered if the window
didn't match any *"normal"* rules (regular GLOBAL
rules are normal).

Just like in the i3 config the `set` directive is
available, so you can make variables.

Some built in magic variables are avaible in the
config:  

- $INSTANCE

- $CLASS

- $CONID

- $WINID


EXAMPLE
-------


``` text
GLOBAL \
  class=URxvt instance=htop, \
  instance=firefox
    title_format $INSTANCE
```

The above rule will set the title_format to the
instance name of all windows, except a URxvt
window with the instance name htop, and firefox
windows.

If $I3_KING_RULES_FILE doesn't exist, a example
rule file will get created. See that file for
details about the syntax.

If you used to have `for_window` rules that
triggered `i3fyra --move` commands. It is
recommended to use the built in varialbe
**$CONID** when executing i3fyra:  

EXAMPLE
-------

``` text
# old i3 version:
for_window [instance=qutebrowser] exec --no-startup-id i3fyra --move C

# with i3 king:
instance=qutebrowser
  exec --no-startup-id i3fyra --conid $CONID --move C
```


(*the `--conid` option in i3fyra is brand new*)

If the `restart` command is issued from i3, all windows lose gets new container IDs, marks are lost and other more or less strange things might happen to the layout. Another thing is that all open IPC sockets are closed and this means that any ipc subscriber would have to be restarted. **i3king** will, when the socket is broken, match all known windows against the rules again, and automatically restart itself. If you for some reason don't want this behaviour, try `--no- restart` and/or `--no-apply` options.


OPTIONS
-------

`--config`|`-c` FILE  
Override the value of the Environment variable
**I3_KING_RULE_FILE** . Or the default value:  
`~/.config/i3king/rules`

`--no-apply`  
If this option is set it will not automatically
apply rules to all windows when the IPC socket is
broken (happens on a crash or on `restart`). This
option has no effect if `--no-restart` is used.

`--no-restart`  
When the IPC socket is broken, i3king will
automatically restart if this option is not set.

`--apply`|`-a`  
Match all existing windows against the rules and
exit.

`--json` JSON  
Parse JSON instead of the output from: `i3-msg -t
subscribe`

`--verbose`  
More verbose output to **STDERR**.

`--dryrun`  
Parse rules but don't execute commands.

`--log` FILE  
Same as verbose but the output is printed to FILE
instead.

`--help`|`-h`  
Show help and exit.

`--version`|`-v`  
Show version and exit.


ENVIRONMENT
-----------

`XDG_CONFIG_HOME`  

defaults to: $HOME/.config

`I3_KING_RULE_FILE`  
Path to file containing rules to be parsed.
defaults to: $XDG_CONFIG_HOME/i3king/rules

DEPENDENCIES
------------
`bash`
`i3-msg`
`gawk`
`i3get`
