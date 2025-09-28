## Description
The command batching was implemented in order to combine or unite commands. \
Although this feature is very specific and not often used in praxis, this feature will stil have its use cases. \
Not at least, cause there is the oppertunity for RichJson modules.

## Syntax
**member:** `{ "key": "#first#second#third:<params>" }` \
**key:** `"#first#second#third:key": { ... }`
> [!NOTE]
> These commands will be executed in order using the result of the previous command if available.

## Example
### Before Applyment
```JS
function do_something() {
    return "Hello World!";
}

{
    "text": "#func#invoke:do_something"
}
```
### After Applyment
```JS
{
    "text": "Hello World!"
}
```
# Auther Recomentation, check out: [[Command Pipeing]]