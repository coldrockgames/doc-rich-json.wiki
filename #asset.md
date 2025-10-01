## Description
The `#asset` command resolves a **GameMaker asset** at runtime. \
This includes assets such as game objects, sprites, animation curves, sounds, scripts, and more.
> [!NOTE]
> In GameMaker, asset names are unique. \
> However, at runtime they are converted into numeric **IDs**, which makes it impossible to reference them directly in JSON.\
> To address this, RichJson provides the `#asset` command.
 
## Syntax
**member:** `{ "key": "#asset:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** The case-sensitive name of the asset you want to reference.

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
