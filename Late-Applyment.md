## Description
If [[String Interpolation]] was not a big deal for you, than Late Applyment is for you. \
Due to the varying timing of resolvement, this can become quite complex. What do we mean by that? \
First we have to understand when RichJson is resolving expressions: \
### Normal Applyment
When reading any JSON file with the raptor (this also includes LG and RACE), \
RichJson is disabling some commands in order to make these commands available for the Late Applyment. \
**Disabled Commands:** [[#self]], [[#twin]], [[#invoke]], [[#choose]], [[#script]], [[#find]], [[#spawn]], [[#states]], [[#ui_root]], [[#ui]] \
After reading any JSON file with the raptor, these commands are going to be enabled again.
### Late Applyment
In order to process the Late Applyment, the data struct simply needs to be resolved again. \
Therefore there are two options:

**1. Manuelly** \
Just call the `rich_json_apply` function:
```JS
/// @func rich_json_apply(_struct, _add_to_cache = true, _cryptkey = FILE_CRYPT_KEY)
/// @desc Resolves RichJson expressions when contained in _struct
/// @param {struct} _struct (root struct)
/// @param {bool} _add_to_cache = true  (are files going to be cached)
/// @param {string} _cryptkey = FILE_CRYPT_KEY
/// @returns {struct} _struct
function rich_json_apply(_struct, _add_to_cache = true, _cryptkey = FILE_CRYPT_KEY) {
```
**2. Automatically** \
When using the raptor `instace_create` function or the SKIN System the Late Applyment is done automatically.
### That's it?
**Of course not!** What makes this feature a real brain breaker is that commands can be influenced by late apply commands. \
Moreover, features like [[Constructor]] and [[Interface]] have also late apply possibilities, but we will come to that later. \
**Okay, so what's the deal than?** _you may ask_ \
We found that there can be many situations in development where this feature can be quite handy. \
Let me demonstrate some usecases with the following examples...
> [!IMPORTANT]
> Again these examples are not intended to show you [[Best Practices]].

## Example 1 Random Monsters
### Before Applyment
```JS
// Image you want some random looking monsters
// spider.json
{
    "sprite_index": "#asset:sprSpiderIdle_type{#choose:1,2,3,4,5}"
}
```
### After Normal Applyment
> [!NOTE]
> The [[#asset]] command was not resolved due to the late apply command [[#choose]].
```JS
// somewhere in gml code:
var init_data = file_read_struct("monsters/spider.json");

{
    "sprite_index": "#asset:sprSpiderIdle_type{#choose:1,2,3,4,5}"
}
```
### After Late Applyment
```JS
// somewhere in gml code:
// Since instance_create automaticly resolves RichJson, the following spiders are going to have random sprites.
var spider1 = instance_create(20, 20, Spider, init_data);
var spider2 = instance_create(20, 40, Spider, init_data);
var spider3 = instance_create(20, 60, Spider, init_data);

{
    "sprite_index": _sprite id_
}
```
## Example 2 Preprocessing
### Before Applyment
```JS
// Image you want to make some preprocessing
// spider.json
{
    // the function 'calculate_health_points' is initialized in the create event of the spieder object
    "hp": "#self#invoke:calculate_health_points"
}
```
### After Normal Applyment
> [!NOTE]
> [[#self]] and [[#invoke]] are late apply commands
```JS
// somewhere in gml code:
var init_data = file_read_struct("monsters/spider.json");

{
    "hp": "#self#invoke:calculate_health_points"
}
```
### After Late Applyment
```JS
// somewhere in gml code:
var spider = instance_create(20, 20, Spider, init_data);

{
    "hp": _calculated hp value_
}
```
## Example 3 Modular Content Creation
### Before Applyment
```JS
// Image you have a base file and a specific monster file
// base.json
{
    "name": null,
    "hp": "#self#invoke:calculate_health_points",
    "stats_text": null
}
// spider.json
{
    "name": "Spider",
    "stats_text": "Name: {#ref:name} \n HP: {#self:hp}"
}
```
### After Normal Applyment
```JS
// somewhere in gml code:
var init_data = struct_join(
    file_read_struct("monsters/base.json"),
    file_read_struct("monsters/spider.json")
);

{
    "name": "Spider",
    "hp": "#self#invoke:calculate_health_points",
    "stats_text": "Name: Spider \n HP: {#self:hp}"
}
```
### After Late Applyment
```JS
// somewhere in gml code:
var spider = instance_create(20, 20, Spider, init_data);

{
    "name": "Spider",
    "hp": 30,
    "stats_text": "Name: Spider \n HP: 30"
}
```
# Auther Recomentation, check out: [[Constructor]]
