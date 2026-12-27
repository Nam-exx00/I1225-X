# NamuhIma Technology I1225-X Instruction Set Architecture Long Module Register & Memory Model

## Content

1. Basic Register
2. Temp Register

## Basic Register

| Register | Width (Unit: Bit) |
|-|-|
| `val` | `32` |
| `prm` | `32` |

## Temp Register

| Register | Width (Unit: Bit) | Count | Bind |
|-|-|-|-|
| `tmp` | `32` | At least `8`. Max `(2 ^ 32) - 1`. | `tmp[0]` binds instruction pointer. (Unit: Byte) |