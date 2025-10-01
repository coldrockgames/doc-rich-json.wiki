## Description
Let us summarize all JSON key features real quick:

### 1. [[Key Command|Command Categories]]
The Key Command is a simple RichJson command that takes a struct as input. \
`"#<command_name>:key": { ...params... }`

### 2. [[Constructor]]
The Constructor is going to be called and joined with the given struct. \
**normal:** `{ "key=<class_name>": { ... } }` \
**late:** `{ "key==<class_name>": { ... } }`

### 3. [[Inheritance]]
The Inheritance is basicly a concatination of RichJson commands, that are going to be joined together, starting from left to right. \
And finaly the given struct is going to be joined. \
`{ "key::#ref:path/to/struct, #file:path/to/file, ... <commands>": { ... } }`

### 4. [[Interface]]
And last but not least the Interface feature allows you to implement multiple interfaces at once, starting from left ro right. \
**normal:** `{ "key;MyInterface1, MyInterface2, ... <interfaces>": { ... } }` \
**late:** `{ "key;;MyInterface1, MyInterface2, ... <interfaces>": { ... } }`

### So now what?
And of course its not a coincident that the above features are listed. **Now things get awesome!** _and a little complicated hihi_ \
Its absolutly possible to use these features **all at once**. Yep, all at once. \
**But be carefull, its only ever allowed to use these features in order!**
Let me give you some examples:

## Examples
### Before Applyment
> [!IMPORTANT]
> If you want to know whath `#twin` does, check out this [[page|#twin]].

```JS
function Coord2() constructor {
     x = 0;
     y = 0;
		
     length_xy = function() { return sqrt(sqr(x) + sqr(y)); }
}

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
     "some_struct": {
         "y": 10
     },

     "#twin:example1=Coord2": {
         "x": 20,
         "y": 20
     },
     "#twin:example2=Coord2::some_struct": {
         "x": 20
     },
     "example3=Coord2::some_struct;ILoggable": {
         "x": 20
     }
}
```
### After Applyment
> [!NOTE]
> I did not use any late applyment features, except for the [[#twin]] command.
```JS
{
     "some_struct": {
         "y": 10
     },

     "example1": { // "#twin:example1=Coord2"
         "x": 20,
         "y": 20,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); }
     },
     "example2": { // "#twin:example2=Coord2::some_struct"
         "x": 20,
         "y": 10,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); }
     },
     "example3": { // "example3=Coord2::some_struct;ILoggable"
         "x": 20,
         "y": 10,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); },
         "__log_string": undefined,
         "get_log_string": function() {
              if (__log_string == undefined) 
                  __log_string = $"{MY_CLASS_NAME} {some_variable} {some_status}";
        
              return __log_string;
         }
     }
}
```

# Now its time for some late apply commands, start with: [[#twin]]
