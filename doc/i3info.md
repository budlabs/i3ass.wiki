This script can be used to get a similar effect as
the popular but never published **i3info** tool often
seen in [budlabs youtube videos](https://youtube.com/c/dubbeltumme)

```bash
#!/bin/bash

while : ; do
  # [[ $(i3get -r ci --print-format '%v') = URxvtourinfo ]] || {
  #   clear
  #   i3get -r ticoymdn --print-format '%k: %v\n'
  # }
  clear
  i3get -r ticoymdn --print-format '%k: %v\n'
  i3-msg -qt subscribe '["window"]'
done
```
