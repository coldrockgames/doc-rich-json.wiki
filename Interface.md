## Description
There is one last puzzel part in order four you to start using all key command features. Since we love interfaces and GML simply dose not have something similar we implemented someting close to intefaces. \
**Recommendation:** Check out the raptor [Interface](https://github.com/coldrockgames/gml-raptor/wiki/Interfaces) wiki and than come back to this page. \
Since there are two types of [[Constructors|Constructor]], we implemented two types of interfaces as well:

**1. Normal Interface** \
The Normal Interface is going to be called instantly when RichJson is resolved. (`file_read_struct` or `rich_json_apply`)

**2. Late Apply Interface** \
The Late Apply Interface is going to be called at [[Late Applyment]].


## Syntax
**mem:** _no implementation_ \
**key (normal):** `{ "key;MyInterface1, MyInterface2, ... <interfaces>": { ... } }` \
**key (late):** `{ "key;;MyInterface1, MyInterface2, ... <interfaces>": { ... } }` \
**interface signs:** `;` | `;;` \
**separator:** `,`

## Example
### Before Applyment
```JS
function ILoggable() constructor {
    
    ctor {
        __log_string = undefined;
    }

    get_log_string = function() {
        if (__log_string == undefined) 
            __log_string = $"{MY_CLASS_NAME} {some_variable} {some_status}";
        
        return __log_string;
    }
}

{
    "interface_struct;ILoggable": {}
}
```
### After Applyment
> [!NOTE]
> How the interface and the `ctor` function implemented everything as specified.
```JS
{
    "interface_struct": {
         "__log_string": undefined,
         "get_log_string": function() {
              if (__log_string == undefined) 
                  __log_string = $"{MY_CLASS_NAME} {some_variable} {some_status}";
        
              return __log_string;
         }
    }
}
```
# Auther Recomentation, check out: [[Advanced Key Syntax]]
