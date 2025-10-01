## Description
By now you can modulary define your game data in JSON files, but something is still missing, right? \
As a game developer, you absolutely want to have **data classes** in your game logic.  
Wouldn't it be great if you could use them **directly in JSON**? \

That's exactly what **Constructors** are for.
There are two types of constructors you need to understand:

**1. Normal Constructor** \
Called instantly when RichJSON is resolved (e.g. via `file_read_struct` or `rich_json_apply`)

**2. Late Apply Constructor** \
Called later during [[Late Applyment]].

## Syntax
**mem:** _no implementation_ \
**key (normal):** `{ "key=<class_name>": { ... } }` \
**key (late):** `{ "key==<class_name>": { ... } }`
### Param(s)
**class_name:** The name of the class that will be constructed.
> [!IMPORTANT]
> Constructor parameters cannot be used.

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
# Author's Recommendation: [[Inheritance]]
