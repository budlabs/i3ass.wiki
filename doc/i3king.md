# `i3king` - window ruler

SYNOPSIS
--------
```text
i3king --config|-c FILE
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

Two built in magic variables are avaible in the
config:  
- $INSTANCE

- $CLASS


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

If $I3_KING_RULES_FILE doesn't exist, a example rule file will get created. See that file for details about the syntax.


OPTIONS
-------

`--config`|`-c` FILE  
Override the value of the Environment variable
**I3_KING_RULE_FILE** . Or the default value:  
`~/.config/i3king/rules`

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
Defaults to $XDG_CONFIG_HOME/i3king/rules
defaults to: $XDG_CONFIG_HOME/i3king/rules

DEPENDENCIES
------------
`bash`
`i3-msg`
