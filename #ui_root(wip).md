## Description
The `#ui_root` command uses the raptor [UI System](https://github.com/coldrockgames/gml-raptor/wiki/UI-Subsystem) in order to add the specified controls.
> [!NOTE]
> This Command works best with the SKIN System!

## Syntax
**mem:** _no implementation_ \
**key:**
```JS
{
     "#states:key": {
          "init_state": "<init_state>",
          "states": [
               { "name": "<name>", "on_enter": "#script:<on_enter>", "on_step": "#script:<on_step>", "on_leave": "#script:<on_leave>" },
               <state_def1>,
               <state_def2>,
               ...
               <state_defx>
          }
     }
}
```
### Param(s)
**init_state (optional):** The first state that is going to be set.

**state_def:** Definition of a state that is going to be added.
* **on_enter (optional):** event scriptor script
* **on_step (optional):** event scriptor script
* **on_leave (optional):** event scriptor script

## Example
### Before Apply
```JS
// somewere in the skin definition:
{
    "MainRoomController": {
         "#ui_root:header": {
              "style": [
                    [ "#asset:Panel", { "skin_flavor": "header_bar", },
                          [ "#asset:Label", { "dock": "#enum:dock.left", "margin_left": 16, "scribble_text_align": "[fa_middle][fa_left]" } ],
                                [ "#asset:ImageButton", {
                                        "sprite_to_use": "#asset:sprSettingsIcon",
                                        "tooltip_text": "=tooltips/settings",
                                        "on_left_click": "#script:ui/open_settings",
                                        "max_width": 64,
                                        "max_height": 64,
                                        "align": [ 1, 2, -16 ] }
                                 ]
                          ]
                     ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": "#enum:dock.top", 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": "#asset:sprHeaderBar"
    }
}
```
### After Late Apply
```JS
// somewere in the skin definition:
{
    "MainRoomController": {
         "header": {
              "style": [
                    [ _asset Panel id_, { "skin_flavor": "header_bar", },
                          [ _asset Label id_, { "dock": "#enum:dock.left", "margin_left": 16, "scribble_text_align": "[fa_middle][fa_left]" } ],
                                [ "#asset:ImageButton", {
                                        "sprite_to_use": "#asset:sprSettingsIcon",
                                        "tooltip_text": "=tooltips/settings",
                                        "on_left_click": "#script:ui/open_settings",
                                        "max_width": 64,
                                        "max_height": 64,
                                        "align": [ 1, 2, -16 ] }
                                 ]
                          ]
                     ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": "#enum:dock.top", 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": "#asset:sprHeaderBar"
    }
}
```

---

### Author’s Recommendation: next read [[#ui]]