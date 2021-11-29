*This page was created for v0.1, if that is not the current latest version this may be out of date.*

## Types
All Types should be referenced as strings to avoid unintended behaviours

Type | Character | Standard?
--- | --- | ---
TextFile | `0` | *true*
Directory | `1` | *true*
CSOPhoneBook | `2` | *true*
ErrorCondition | `3` | *true*
BinHexFile | `4` | *true*
DOSFile | `5` | *true*
UuencodedFile | `6` | *true*
IndexServer | `7` | *true*
TelnetSession | `8` | *true*
BinaryFile | `9` | *true*
RedundantServer | `+` | *true*
GIFImage | `g` | *true*
Image | `I` | *true*
TN3270Session | `T` | *true*
Information | `i` | **false**

*Note: Gopher was designed to be extensible via new entity types, non-standard entities should not cause Gopher Clients issues.*

## Entities
### Base Entity
#### Properties
Property | Description | Optional | Default
--- | --- | --- | ---
"type" | Entity Type, see [#Types](#Types) | **false**
"description" | One-line description of Entity | **false**
"weight" | Where the Entity should sit in the menu | *true* | `0`
"selector" | The value the client should send to access | *true* | `null`
"attributes" | Attributes Object, see [#Attributes](#Attributes) | *true* | `undefined`

These properites are considered valid on every entity type. A missing selector will make the entity unaccessible outside the menu listing it.

### TextFile (Type: `0`)
Used for plantext files, will send the contents of the file and then the gopher termination line unlike binary files.

#### Properties
Property | Description | Optional | Default
--- | --- | --- | ---
"file" | The file containing the content | **false**

#### Example
```json
{
	"type": "0",
	"selector": "readme",
	"description": "Read this first before browsing",
	"file": "readme.txt",
	"weight": -1
}

```

### Directory (Type: `1`)
Used to describe a directory within the structure.

#### Properties
Property | Description | Optional | Default
--- | --- | --- | ---
"directory" | The directory the entity is describing | **false** 

#### Example
```json
{
	"type": "1",
	"selector": "thoughts",
	"descriptions": "Cheth's stream of consciousness",
	"directory": "cheth-thoughts",
	"weight": 4 
}
```

### Information (Type: `i`)
Used as a stub entry within a menu to pass information on to the client without using a placeholder document.

#### Properties
The Information Entity does not implement any properties beyond the Base Entity.

It is also best practise not to include a `selector` property as it is not meant to be selectable.

#### Example
```json
{
	"type": "i",
	"description": "Welcome to June 7 Global Information Server!",
	"weight": -10
}
```