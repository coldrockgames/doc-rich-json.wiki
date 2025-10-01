## Description
The `#merge_folder`command works very similar to the [[#join]] command, </br>
but instead of referencing individual structs or arrays, it merges **all files contained in a referenced folder** into a single struct.

## Syntax
**mem:** `{ "key": "#merge_folder:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define which folder is going to be merged like 'path/to/folder'.

## Example
### Before Applyment
```JS
// For sake of simplicity:
// Let us assume that the folder named 'normal_spider' located in 'monsters'
// has the following files contained:
// - definition.json
{
    "name": "=lg/path/to/name",
    "aggro_range": 50
}
// - skin.json
{
    "sprite_index": "#asset:sprNormalSpiderIdle",
    "image_xscale": 0.8,
    "image_yscale": 0.8
}
// - stats.json
{
    "base_stats": {
        "level": 5,
        "max_level": 40,
        "hp": 20,
        "max_hp": 90,
        "move_speed": 8
    }
}

// And that there is a master file that merges the 'normal_spider' folder:
{ // <-- root
    "normal_spider": "#merge_folder:monsters/normal_spider",
}
```
### After Applyment
> [!NOTE]
> Keep in mind that this is only an example, not a best practise guid. \
> There are better ways to handle stuff like that.

```JS
{
    "normal_spider": {                                  // "#merge_folder:monsters/normal_spider"
        "name": "=lg/path/to/name",
        "aggro_range": 50,
        "sprite_index": _sprite id_,
        "image_xscale": 0.8,
        "image_yscale": 0.8,
        "base_stats": {
            "level": 5,
            "max_level": 40,
            "hp": 20,
            "max_hp": 90,
            "move_speed": 8
        }
    }
}
```
# Auther Recomentation, check out next: [[#func]]
