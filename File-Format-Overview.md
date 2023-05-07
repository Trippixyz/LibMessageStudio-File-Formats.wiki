## File Header
Each File Format from LibMessageStudio uses the same header with their magic.

| Offset | Size  | Description                                      |
|:------ |:----- |:------------------------------------------------ |
| 0x00   | 8     | Magic number                                     |
| 0x08   | 4     | [ByteOrder Preamble](#ByteOrder-Preamble)        |
| 0x0C   | 1     | Message encoding (0=UTF-8, 1=UTF-16, 2=UTF-32)   |
| 0x0D   | 1     | Version number (always 3?)                       |
| 0x0E   | 2     | Number of sections                               |
| 0x10   | 2     | Unknown (always 0?)                              |
| 0x12   | 4     | Filesize                                         |
| 0x16   | 10    | Padding                                          |

### ByteOrder Preamble
The ByteOrder has 4 bytes reserved but can use 2 or 4 depending on the Encoding:

| ByteOrder    | Encoding | Value        |
|:-----------  |:-------- |:------------ |
| BigEndian    | UTF8/16  | `0xFEFF`     |
| LittleEndian | UTF8/16  | `0xFFFE`     |
| BigEndian    | UTF32    | `0x0000FEFF` |
| LittleEndian | UTF32    | `0xFFFE0000` |

## Section
Most Sections among all File Formats follow this structure.

| Offset | Size  | Description                          |
|:------ |:----- |:------------------------------------ |
| Header                                              |||
| 0x00   | 4     | Section magic                        |
| 0x04   | 4     | Section size ``n`` (without header)  |
| 0x08   | 8     | Padding                              |
| Section                                             |||
| 0x10   | ``n`` | Section Data                         |

## Label Sections
Many Sections in the File Formats are Label Sections. \
A Label Section is divided into a Hash Table and the Labels.

The following algorithm is used to calculate the hash:
```python
def calc_hash(label, num_slots):
    hash = 0
    for char in label:
        hash = hash * 0x492 + ord(char)
    return (hash & 0xFFFFFFFF) % num_slots
```

## Hash Table
| Offset | Size       | Description                          |
|:------ |:---------- |:------------------------------------ |
| 0x00   | 4          | Number of slots                      |
| 0x04   | 8 per slot | [Hash tabls slots](#Hash-Table-Slot) |

### Hash Table Slot
| Offset | Size       | Description                          |
|:------ |:---------- |:------------------------------------ |
| 0x00   | 4          | Number of labels                     |
| 0x04   | 4          | Offset to [labels](#Label)           |

## Label
| Offset      | Size       | Description                            |
|:----------- |:---------- |:-------------------------------------- |
| 0x00        | 1          | Length of label string `n`             |
| 0x01        | 4          | Label string (without null terminator) |
| 0x01 + `n`  | 4          | Message index                          |