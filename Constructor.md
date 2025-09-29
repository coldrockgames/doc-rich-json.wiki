## Description
So now you are able to modulary define your game data in JSON files, but there is still something missing, don't you think? \
And we thought so too, as a game developer you absolutly want to have data classes in your game logic and wouldn't it be great if you could directly use them in JSON? \
If that's the case, than start by understanding the following two types of constructors:

**1. Normal Constructor** \
The Normal Constructor is going to be called instantly when RichJson is resolved. (`file_read_struct` or `rich_json_apply`)

**2. Late Apply Constructor** \
The Late Apply Constructor is going to be called at [[Late Applyment]].

## Syntax
**mem:** _no implementation_ \
**key (normal):** `{ "key=<class_name>": { ... } }` \
**key (late):** `{ "key==<class_name>": { ... } }`
### Param(s)
**class_name:** Name of the class that is going to be constructed.
> [!IMPORTANT]
> Constructor parameters can not be used.

## Example
### Before Applyment
```JS
function DataClass() : constructor {
     name = undefined;
     hp = 40;
}

{
    "some_struct=DataClass": {
         "name": "Hawkmax"
    }
}
```
### After Applyment
```JS
{
    "some_struct": {
         "name": "Hawkmax",
         "hp": 40
    }
}
```
# Auther Recomentation, check out: [[Inheritance]]
