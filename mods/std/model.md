# NamuhIma Technology I1225-X Instruction Set Architecture Standard Module Register & Memory Model

## Content

1. Basic Register
2. Temp Register
3. Memory

## Basic Register

| Register | Width (Unit: Bit) |
|-|-|
| `val` | `16` |
| `prm` | `16` |

## Temp Register

| Register | Width (Unit: Bit) | Count | Bind |
|-|-|-|-|
| `tmp` | `16` | At least `8`. Max `2 ^ 16`. | `tmp[0]` binds instruction pointer. |

## Memory

| Item | Width (Unit: Bit) | Bind |
|-|-|-|
| Memory | `8` | System Memory |