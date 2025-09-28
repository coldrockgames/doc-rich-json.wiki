## Description
The `#scribble` command simply resolves a [scribble color](https://www.jujuadams.com/Scribble/#/latest/).
 
## Syntax
**member:** `{ "key": "#scribble:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitiv name of the color consant you want to reference.

## Example
### Before Applyment
```JS
{ // <-- root
    // in the above line the `#scribble` command is going to reference the color named 'title'
    "ref_scribble": "#scribble:title"
}
```
### After Applyment
```JS
{
    "ref_scribble": _runtime color value_
}
```
# Auther Recomentation, check out: [[#color]]
