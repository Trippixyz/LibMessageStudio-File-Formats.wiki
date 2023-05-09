**M**essage **S**tudio **B**inary **F**lowchart is a file format responsible for containing flowcharts. As some of this information _might_ be game specific, certain games will be covered in different sections when enough documentation is available.

## File Header
MSBF uses the standard [LMS Header](File-Format-Overview#File-Header) with the magic `MsgFlwBn`.

## FLW3 Section
This Section is responsible for holding all the [nodes](#Nodes). The header is the standard [section header](File-Format-Overview#Section). Following the header, is some information on the node entries.

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2  | Node count |
| 0x02 | 2  | Unknown count? |
| 0x04 | 12 | Padding |

### Nodes
Actions defined within the FLW3 Section are done via nodes. The structure of a node is as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 1 | Node count |
| 0x01 | 1|  Node subtype |
| 0x02 | 2 | Unknown (Padding?) |
| 0x04 | 12 | A collection of 6 shorts |

Each node has invisible attribute that is an index. This is not written to each node. This index is used to point to next node in event flow. Every node has one short that dictates the next flow node index.

### Node types
The type of node dictate the action that will be preformed. Each node type contains different shorts that determine different arguments passed into the node. These can be game specific. 

#### Entry Node 
This node is simple. It only contains one short that dictates the next flow index. This node type is strictly used with FEN1 labels. Each label contains an entry node.
| Offset | Size | Description |
| --- | --- | --- |
| 0x00 | 2 | Unused |
| 0x02 | 2 | Unused |
| 0x04 | 2 | Next node index |
| 0x04 | 2 | Unused| 
| 0x06 | 2 | Unused
| 0x08 | 2 | Unused |

## FEN1 Section
This section stores the [labels](File-Format-Overview#Label-Sections) for the FLW3 section. Each label is a specific event which contains nodes. It is worth noting that the UInt32 located at the end of a label points to the index of the entry node. This acts like the entry to the start of the event.