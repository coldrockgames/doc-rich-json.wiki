## Description
The reference command is one of the core commands which is the reason why RichJson became so highly modular in the first place and also the origin of every other command that followed after. It is very important to get this command right, but no pressure, it is very straight forward.

## Syntax
**mem:** `{ "key": "#ref:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a member like this 'my/path/to/member', the path needs to be absolut starting from current root.

## Example
### Before Applyment
```JS
{ // <-- root
    "some_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },
    // in the above line the `#ref` command is going reference the member `some_array` of the struct 'some_struct'
    "ref_array": "#ref:some_struct/some_array",
    "ref_string": "#ref:some_struct/some_string",
    "ref_struct": "#ref:some_struct"
}
```
### After Applyment
> [!NOTE]
> Please do not get confused of the term 'reference' here, \
> it absolutly depends on the data type, if the given member is going to be realy referenced.
```JS
{
    "some_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },
    "ref_array": [ 0, 1, 2, 3 ],                 // "#ref:some_struct/some_array"
    "ref_string": "hi I am a string:)",          // "#ref:some_struct/some_string"
    "ref_struct": {                              // "#ref:some_struct"
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    }
}
```
# Author's Recommendation: See also: [[#global]]
