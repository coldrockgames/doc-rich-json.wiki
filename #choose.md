## Description
The `#choose`command simply chooses a randome value of comma separated list at [[Late Applyment]] using the [gml choose function](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Maths_And_Numbers/Number_Functions/choose.htm).

## Syntax
**mem:** `{ "key": "#choose:<comma_separated_list>" }` \
**key:** _no implmentation_
### Param(s)
**comma_separated_list:**  Defines a comma spearated list like 'some,randome,values,10,20'.

## Example
### Before Applyment
```JS
{
    "randome_value1": "#choose:10,20,30,40,50",
    "randome_value2": "#choose:10,20,30,40,50",
    "randome_value3": "#choose:10,20,30,40,50"
}
```
### After Late Applyment
```JS
{
    // "#choose:10,20,30,40,50"
    "randome_value1": 20,
    "randome_value2": 40,
    "randome_value3": 10
}
```
# Author’s Recommendation, next up: [[Create a Module]]
