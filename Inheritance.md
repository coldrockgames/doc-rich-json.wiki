## Description
When used right, this is where the real magic happens, its one of the main reasons why RichJson is so highly modular and redundancy saving. \
Let me present to you RichJson's **Mulit Inheritance**!

## Syntax
**mem:** _no implementation_ \
**key:** `{ "key::#ref:path/to/struct, #file:path/to/file, ... <commands>": { ... } }` \
**inheritance sign:** `::` \
**command separator:** `,`

## Example
### Before Applyment
> [!NOTE]
> [[#ref|#ref (reference)]] can be left out.
```JS
// some_file.json
{
    "some_value": 80
}

{
    "parent_struct": {
        "some_value": "Hello World!"
    }

    "child_struct1::parent_struct": {                  // #ref was left out
        "some_other_value": "#ref:parent_struct"
    },
    "child_struct2::parent_struct, #file:some_file": {},
    "child_struct3::#file:some_file, parent_struct": {},
    "child_struct4::#file:some_file, parent_struct": {
        "some_value": "Hawkmax"
    }
}
```
### After Applyment
> [!IMPORTANT]
> Inheritance may has some similarities to the [[#join]] command, \
> but keep in mind that RichJson Inheritance acts a lot diffrent when it comes to reference data types. \
> In particular, child structs will **never** have references to parten members.
```JS
// some_file.json
{
    "some_value": 80
}

{
    "parent_struct": {
        "some_value": "Hello World!"
    }

    "child_struct1": {                             // parent_struct
        "some_value": "Hello World!",
        "some_other_value": {                      // #ref:parent_struct
            "some_value": "Hello World!"
        }
    },
    "child_struct2": {                             // parent_struct, #file:some_file
        "some_value": 80
    },
    "child_struct3": {                             // #file:some_file, parent_struct
        "some_value": "Hello World!"
    },
    "child_struct4": {                             // #file:some_file, parent_struct
        "some_value": "Hawkmax"
    }
}
```
# Auther Recomentation, check out: [[Interface]]
