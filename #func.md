## Description
The `#func` command acts very similar to the [[#asset]] command, despite the fact that it is used to reference global functions.
> [!IMPORTANT]
> Why not using the `#asset` command you may ask? \
> Its because the `#asset` command does not check whether it is a function.

## Syntax
**member:** `{ "key": "#func:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitive gml function name.

## Example
### Before Applyment
```JS
// somewhere in gml code:
function do_something() { ... }

{ // <-- root
    // in the above line the `#func` command is going reference the global function `do_something`
    "ref_func": "#func:do_something"
}
```
### After Applyment
```JS
{
    "ref_func": _function pointer_
}
```
# Auther Recomentation, check out next: [[#copy]]
