## File Header
Each File Format from LibMessageStudio uses the same header with their magic.

| Offset | Size  | Description                                      |
|:------ |:----- |:------------------------------------------------ |
| 0x0    | 8     | Magic number                                     |
| 0x8    | 4     | [ByteOrder Preamble](#ByteOrder-Preamble)        |
| 0xC    | 1     | Message encoding (0=UTF-8, 1=UTF-16, 2=UTF-32)   |
| 0xD    | 1     | Version number (always 3?)                       |
| 0xE    | 2     | Number of sections                               |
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
| 0x0    | 4     | Section magic                        |
| 0x4    | 4     | Section size ``n`` (without header)  |
| 0x8    | 8     | Padding                              |
| Section                                             |||
| 0x10   | ``n`` | Section Data                         |