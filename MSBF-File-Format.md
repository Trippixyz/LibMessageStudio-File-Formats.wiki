**M**essage **S**tudio **B**inary **F**lowchart is a file format responsible for containing flowcharts. 

## File Header
MSBF uses the standard [LMS Header](File-Format-Overview#File-Header) with the magic `MsgFlwBn`.

## FLW3 Section
This Section is responsible for holding all the [nodes](#Nodes). The header is the standard [section header](File-Format-Overview#Section). Following the header, is some information on the node entries.

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2  | Node count `n` |
| 0x02 | 2  | Branch table node count `c` |
| 0x04 | 12 | Padding |
| 0x10 | `n` * 16 | [Nodes](#Nodes)

After the nodes comes a branch table and a string table.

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
| 0x01 | MESSAGE | A node used to prompt a message from a msbt.|
| 0x02 | BRANCH |  A node used to branch into different nodes via the branch table depending on a condition |
| 0x03 | EVENT | A node used to prompt an action on-screen |
| 0x04 | ENTRY | A node used to entry into event data, acts as a starting point |
| 0x05 | JUMP | Unknown what this node does as of now |

## Entry Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2 | Unused  |
| 0x02 | 2 | Next flow node index |
| 0x04 | 2 | Unused   |
| 0x06 | 2 | Unused   |
| 0x08 | 2 | Unused   |

## Event
## Branch
## Message

## Branch Table
Nodes that are of type branch utilize the branch table to go to different nodes. More information is shown in the branch node section.

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | `c` * 2 | List of node id shorts |

## FEN1 Section
This section stores the [labels](File-Format-Overview#Label-Sections) for the FLW3 section. Each label is a specific event which contains nodes. It is worth noting that the UInt32 located at the end of a label points to the index of the entry node. This acts like the entry to the start of the event.