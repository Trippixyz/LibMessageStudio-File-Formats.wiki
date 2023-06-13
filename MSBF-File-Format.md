**M**essage **S**tudio **B**inary **F**lowchart is a file format responsible for containing flowcharts. 

## File Header
MSBF uses the standard [LMS Header](File-Format-Overview#File-Header) with the magic `MsgFlwBn`.

## FLW3 Section
This Section is responsible for holding all the [nodes](#Nodes). The header is the standard [section header](File-Format-Overview#Section). Following the header, is some information on the node entries.

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2  | Node count |
| 0x02 | 2  | Branch table node count  (See [branch table](#branch-table)) |
| 0x04 | 12 | Padding |
| 0x10 |  | [Nodes](#Nodes)
|      |   | Branch ID Table
|      |         | Action Table

## Nodes
Actions defined within the FLW3 Section are done via nodes. The structure of a node is as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 1 | Node type |
| 0x01 | 1|  Parameter type |
| 0x02 | 2 | Reserved |
| 0x04 | 2 | Parameter value |
| 0x06 | 10 | Collection of 5 shorts |

### Node Types
| Value | Name | Description |
| --- | --- | --- |
| 0x01 | MESSAGE | A node used to prompt a message from a msbt. Labels are not utilized. |
| 0x02 | BRANCH |  A node used to branch into different nodes via the branch table. |
| 0x03 | EVENT | A node used to prompt an action or event | 
| 0x04 | ENTRY | A node used to entry into event data, acts as a starting point |
| 0x05 | JUMP/UNK? | Unknown what this node does as of now |

### Parameter Types
| Value | Description |
| --- | --- |
| 0x00 | Unknown |
| 0x01 | Unknown |
| 0x02 | Unknown | 
| 0x03 | Unknown |
| 0x04 | Unknown |
| 0x05 | Offset to a null-terminated string action in the [action table](#action-table) |
| 0x06 | Unknown |

### Entry Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2 | Unused  |
| 0x02 | 2 | Next flow node index |
| 0x04 | 2 | Unused   |
| 0x06 | 2 | Unused   |
| 0x08 | 2 | Unused   |

### Event Node

### Branch Node 
| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2 | Unused  |
| 0x02 | 2 | Next flow node index |
| 0x04 | 2 | Unk |
| 0x06 | 2 | Branch table node count |
| 0x08 | 2 | Starting index into the branch table |

### Message Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2 | Unused  |
| 0x02 | 2 | Next flow node index |
| 0x04 | 2 | Unk (Seems to be set as a constant value a lot of the time) |
| 0x06 | 2 | MSBT Message Index|
| 0x08 | 2 | Unused |

The short at `0x06` is the same value as the message index short at the end of the corresponding message's msbt label.

## Branch Table
Nodes that are type branch utilize the branch table to go to different nodes. More information on how this is utilized is in the branch node section.

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | `c` * 2 | List of node id shorts |

## Action Table 
Nodes who's `ParameterType` is 5 utilize this action table. The action table a list of null-terminated string with no specified length for the chunk. All nodes reference a string via their `Parameter value` short as an offset to the action. 

As far as it is known, the string's located are game specific actions, likely an animation name or some sort of script action where it is used by a string that is parsed at runtime.

## FEN1 Section
This section stores the [labels](File-Format-Overview#Label-Sections) for the FLW3 section. Each label is a specific event which contains nodes. It is worth noting that the UInt32 located at the end of a label points to the index of the entry node. This acts like the entry to the start of the event.