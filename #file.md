## Description
The `#file` command reads a **JSON file** and assigns its contents to the given member. \
For reference, see also the Raptor function `file_read_struct`[here](https://github.com/coldrockgames/gml-raptor/wiki/File-Access-%28Sync-Async%29).
> [!NOTE]
> The `#file` command can only be used to read a JSON file that has a root struct. \
> Therefore JSON files with a array as root would not work!
 
## Syntax
**member:** `{ "key": "#file:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a JSON file like this 'my/path/to/file', the path needs to be absolut starting from 'datafiles' folder located in your project folder.

## Example
### Before Applyment
<img width="402" height="437" alt="image" src="https://github.com/user-attachments/assets/71893325-cd3e-48b2-979c-6e9fb86258d0" />

```JS
{ // <-- root
    // in the above line the `#file` command is going to reade the JSON file named `default_skin`
    "ref_file": "#file:skins/default_skin"
}
```
### After Applyment
```JS
{
    "ref_file": _content of the JSON file_
}
```
> [!IMPORTANT]
> If the given JSON file has RichJson commands contained, \
> these commands are going to be resolved as well! \
> Quite handy right? ;)

This command gives you the abbility to make your file structure highly modifyable without changing any line of gml code! \
Since it is now possibly to have one master file that references all other data files. But its getting even better with the `#folder` command!
# Auther Recomentation, check out: [[#folder]]
