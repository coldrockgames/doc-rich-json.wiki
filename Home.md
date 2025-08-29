# Welcome!

`RichJson` is a powerful extension of the JSON format, \
designed to make your game data highly modular and modifiable on the fly.

> [!NOTE]
> Please note: RichJson is not MIT Licensed and not Freeware.\
> A `raptor Pro` License is required.

## Key Features
* RichJson is not violating any JSON format konventions which means it can be read by any other JSON parser.
* What makes RichJson special against normal JSON files is its modularity which can be achieved by using the following features:
  * referencing JSON objects/files/folders and GameMaker assets/globals
  * inheriting JSON objects/files/folders
  * calling of GameMaker constructor functions 
  * implementing raptor interfaces
  * using nested string interpolations
* But there is more than that! RichJson offers a bunch of different commands, which allowes you to use some GameMaker and raptor features like:
  * finding gameobjects (gml `with` command)
  * choose a value randomly (gml `choose` function)
  * defining colors (gml constants, rgb, bgr, hsv and scribble colors)
  * coping of JSON objects/files/folders
  * merging folders to one signle JSON object
  * referencing scriptor scripts as callback functions
  * defining Collage sprite sheets
  * defining raptor UI trees
* And if that were not enough, there is also the possibility of creating custom modules, in order to implement new commands for your specific usecase. And there will be usecases, I can promise you that ;)

> [!NOTE]
> Please note: I often used the term JSON object.\
> A JSON object is equal to a struct in GameMaker.\
> For now on I will only use the term struct since its shorter.

## How does it look like?
### 1. Just create a JSON file
```js
{ // root struct
	"data": {
		"member1": "member1",
		"member2": "member2",
		"member3": "member3"
	},
	"reference_of_data": "#ref:data" // this is were the magic happens #ref is a RichJson command,
                                      // which will resolve the path starting at the file root
}
```

### 2. Read the file with the raptor function `file_read_struct` or `file_read_struct_async`
```js
var struct = file_read_struct(<filepath>);
```

### How will the result struct (file) look like?
```js
{ // root struct
	"data": { // this struct has the same reference id as the "reference_of_data" struct
		"member1": "member1",
		"member2": "member2",
		"member3": "member3"
	},
	"reference_of_data": { // this struct has the same reference id as the "data" struct
		"member1": "member1",
		"member2": "member2",
		"member3": "member3"
	}
}
```

And of course you do not have to name your member "reference_of_data" in order to use the command `#ref`.
Member names are only relevant for path declarations.

Start by understanding the reference command [here](https://github.com/coldrockgames/doc-rich-json/wiki/%23ref-%28reference%29).
