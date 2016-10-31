## Use adhoc commands from bash scripting

### From a git repo get / print current working director ... similar to pwd but only from a git repo
> echo $(git rev-parse --show-toplevel) 