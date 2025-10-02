## Description
The `#self`command uses the same behaviour like [[#twin]], \
but instead of cloning the given struct, it can be used to reference members at [[Late Applyment]]. \
For example, when the root struct becomes the object that is going to be created, its than possible to reference members of this object. \
If this sounded confusing to you, please check out the [[#twin]] command first, where this behaviour get's explained indept.

## Syntax
**mem:** `{ "key": "#self:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a member like this 'my/path/to/member'.

## Example
### Before Applyment
```JS
var init_struct = { // init struct 
    ref_sprite_index: "#self:sprite_index",
    ref_image_alpha: "#self:image_alpha",
    ref_some_function: "#self:some_function"
}

var obj = instance_create(20, 20, "MyLayer", Spider, init_struct);
```
### After Late Applyment
> [!IMPORTANT]
> Notice how `#self` acts as the current root, in this case, it is going to be the object, since its a late apply command. \
> `#self` != self --> `#self` == root struct
```JS
{ // <-- obj struct
    ref_sprite_index: _sprite id of obj_,
    ref_image_alpha: 1,
    ref_some_function: function() { // function pointer of 'some_function'
         ilog("Hello World!");
    }
}

// the following conditions are true:
obj.ref_sprite_index == obj.sprite_index
obj.ref_image_alpha == obj.image_alpha
obj.ref_some_function == obj.some_function
```
# Author’s Recommendation: Next up: [[#invoke]]
