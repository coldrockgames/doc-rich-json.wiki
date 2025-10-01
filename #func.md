## Description
The `#func` command works similar to [[#asset]], but instead of referencing assets, it is used to **reference global functions**.
> [!IMPORTANT]
> Why not simply use the `#asset` command you may ask? \
> Because the `#asset` command does not verify whether the given reference is actually a **function**.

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
