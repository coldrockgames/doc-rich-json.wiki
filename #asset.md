## Description
The `#asset` command resolves a **GameMaker asset** at runtime. \
This includes assets such as game objects, sprites, animation curves, sounds, scripts, and more.
> [!NOTE]
> Asset names are unique in GameMaker, \
> but they are becoming numbers (ids) at runtime, making it impossible to reference them in JSON. \
> Therefore we decided to implement an `#asset` command.
 
## Syntax
**member:** `{ "key": "#asset:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitiv name of the asset you want to reference.

## Example
### Before Applyment
<img width="399" height="177" alt="image" src="https://github.com/user-attachments/assets/4aa8085c-7ca1-4901-8234-20489c76df51" />

```JS
{ // <-- root
    // in the above line the `#asset` command is going to reference the sprite named `sprDefaultButton`
    "ref_asset": "#asset:sprDefaultButton"
}
```
### After Applyment
```JS
{
    "ref_asset": _runtime asset id_
}
```
# Auther Recomentation, check out: [[#file]]
