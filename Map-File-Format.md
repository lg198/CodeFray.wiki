# CodeFray Map File Format

The CodeFray game uses `.cfmap` files to denote maps. This document will denote the format of data stored within the file.

CodeFray uses a DataInputStream and a DataOutputStream for reading and writing level files, respectively. its implementation writes the specified item (string or int) separated by the U+0006 Acknowledge character. There is no such character at the end of the stream, however one proceeds the stream. The following table describes the order in which items are read and written.

All strings are UTF-8.

## Order

|Name|Type|Description|
|----|----|-----------|
|mapName|String|Name of the map|
|mapAuthor|String|The author of the map|
|mapWidth|int|Width of the map|
|mapHeight|int|Height of the map|
The following is repeated for each cell:

|Name|Type|Description|
|----|----|-----------|
|x|int|X-Position of the cell|
|y|int|Y-Position of the cell|
|type|int|Type of cell. One of [0: empty, 1: wall, 2: flag, 3: win]|
|team|int|(Optional) Only applies to flag or win cells. One of [0: red, 1: blue]|
Next, there is a properties section for the golem spawning layout:

|Name|Type|Description|
|----|----|-----------|
|amount|int|Amount of golems (in total, so both teams!)|
The following is repeated for each golem:

|Name|Type|Description|
|----|----|-----------|
|x|int|X-Position of the golem|
|y|int|Y-Position of the golem|
|type|int|The type of golem. One of [0: Runner, 1: Defender, 2: Assault]|
|team|int|The golem's team. One of [0: red, 1: blue]|

That is all you need to create a map! Remember: the information is written in sequential order, from the top of this section to the bottom, while following repeat directions. the file extension is `.cfmap`. Design a better map editor! Do it, you won't!