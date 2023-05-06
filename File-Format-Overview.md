# File Header

| Offset | Size  | Description                                      |
|:------ |:----- |:------------------------------------------------ |
| 0x0    | 8     | Magic number                                     |
| 0x8    | 4     | ByteOrder                                        |
| 0xC    | 1     | Message encoding (0=UTF-8, 1=UTF-16, 2=UTF-32)   |
| 0xD    | 1     | Version number (always 3?)                       |
| 0xE    | 2     | Number of sections                               |
| 0x10   | 2     | Unknown (always 0?)                              |
| 0x12   | 4     | Filesize                                         |
| 0x16   | 10    | Padding                                          |