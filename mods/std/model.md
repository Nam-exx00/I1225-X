# NamuhIma Technology I1225-X Instruction Set Architecture Standard Module Register & Memory Model

## Content

1. Basic Register
2. Temp Register
3. Memory Item
4. Memory Allocation

## Basic Register

| Register | Width (Unit: Bit) |
|-|-|
| `val` | `16` |
| `prm` | `16` |

## Temp Register

| Register | Width (Unit: Bit) | Count | Bind |
|-|-|-|-|
| `tmp` | `16` | At least `8`. Max `(2 ^ 16) - 1`. | `tmp[0]` binds instruction pointer (Unit: Byte). |

## Memory Item

| Item | Width (Unit: Bit) | Bind |
|-|-|-|
| Memory | `8` | System Memory |

## Memory Allocation

Usually most of the memory space is free, except for some areas:

| Address | Bind |
|-|-|
| `0000` | Format (0 = unk) |