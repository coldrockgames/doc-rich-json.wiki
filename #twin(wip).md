## Description
The `#twin` command works like [[#copy]] command, except for the fact that it is a [[late apply command|Late Applyment]]. \
It is used to recursively clone structs or arrays. [deep_copy](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers)
### What's the usecase?
Right away the `#twin` command has some history, and was first implemented for our steam game [ENNEAD](https://www.coldrock.games/www/unannounced.php) due to some reference issues with runtime data, where more than one object shared data with the others and that's why we implemented to command in the first place. \
The usecase is very specific in my opinion, but we keept it as generic as possible, it is commonly used in the raptor [SKIN](https://github.com/coldrockgames/gml-raptor/wiki/UI-Skins) system, \
since the SKIN system makes runtime data injection very needly. \
For shake of simplicity I will not use the SKIN system in the example, but keep in mind that application 


## Syntax
**member:** _no implementation_ \
**key:** `{ "#twin:key": { ... }`
### Param(s)
There are no parameters, just a struct that is going to be cloned. ([deep_copy](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers))

## Example
### Before Applyment
```JS
{ // <-- root
    "#twin:some_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    }
}
```
### After Late Applyment
```JS
{
    "some_struct": {                          // <-- new struct reference (some_struct != some_struct from Before Applyment)
        "some_array": [ 0, 1, 2, 3 ],         // <-- new array reference
        "some_string": "hi I am a string:)"
    },
}
```
# Auther Recomentation, check out: [[#self]]