## Description
The `#folder` command simply reads all JSON files from a folder and assigns them to the given member. \
In order to get a better understanding, check out the raptor `directory_read_data_tree` function [here](https://github.com/coldrockgames/gml-raptor/wiki/File-Access-%28Sync-Async%29).
 
## Syntax
**member:** `{ "key": "#folder:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a folder file like this 'my/path/to/folder', the path needs to be absolut starting from 'datafiles' folder located in your project folder.

## Example
### Before Applyment
<img width="402" height="437" alt="image" src="https://github.com/user-attachments/assets/71893325-cd3e-48b2-979c-6e9fb86258d0" />

```JS
{ // <-- root
    // in the above line the `#folder` command is going to read all JSON files fo named `default_skin`
    "ref_folder": "#folder:skins"
}
```
### After Applyment
```JS
{
    "ref_folder": {
        "game": _content of the folder_,
        "ui": _content of the folder_,
        "default_skin": _content of the JSON file_,
        "default_theme": _content of the JSON file_
    }
}
```
# Auther Recomentation, check out: [[#join]]
