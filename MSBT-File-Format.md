This File Format is responsible for containing message strings, which are looked up by a label string.

## Header
Uses the [LMS Header](File-Format-Overview#File-Header) with the magic `MsgStdBn`.

## Sections
| Type   | Description                             |
|:------ |:--------------------------------------- |
| LBL1   | [Message labels](#LBL1-Section)          |
| ATR1   | Attributes                              |
| TSY1   | Style indices                           |
| ATO1   | Unknown                                 |
| TXT2   | Message strings                         |

## LBL1 Section
