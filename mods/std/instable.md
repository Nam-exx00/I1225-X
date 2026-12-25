# NamuhIma Technology I1225-X Instruction Set Architecture Standard Module Insturction Table

> All operations are **little-endian**. If `end` is binary `11` then matches opcode with `imm`.

## Content

1. I-Type Teleport
2. R-Type Teleport
3. Basic Operation
4. Bitwise Operation
5. Shift Operation
6. Data Compare
7. Condition Jump
8. Memory Operation
9. Information Query
10. System Operation

## I-Type Teleport

| Opcode | Bit | Action |
|-|-|-|
| `lim` | `00` | Set `val` to `imm`. |
| `aim` | `01` | Perform addition with `val` and `imm`, result at `val`. |
| `bim` | `10` | Perform a left shift on `val` and `imm`, result at `val`. |

## R-Type Teleport

| Opcode | Byte | Action |
|-|-|-|
| `mov` | `00` | Copy `val` to `prm`. |
| `set` | `01` | Copy `val` to `tmp[prm]`. |
| `get` | `02` | Copy `tmp[prm]` to `val`. |

## Basic Operation

| Opcode | Byte | Action |
|-|-|-|
| `add` | `03` | Perform addtion on `val` and `prm`, result at `val`. |
| `sub` | `04` | Perform subtraction on `val` and `prm`, result at `val`. |

## Bitwise Operation

| Opcode | Byte | Action |
|-|-|-|
| `and` | `05` | Perform an AND operation on `val` and `prm`, result at `val`. |
| `or` | `06` | Perform an OR operation on `val` and `prm`, result at `val`. |
| `xor` | `07` | Perform an XOR operation on `val` and `prm`, result at `val`. |

## Shift Operation

| Opcode | Byte | Action |
|-|-|-|
| `lsf` | `08` | Perform a left shift on `val` and `prm`, result at `val`. |
| `rsf` | `09` | Perform a right shift on `val` and `prm`, result at `val`. |
| `ars` | `0A` | Perform an arithmetic right shift on `val` and `prm`, result at `val`. |

## Data Compare

| Opcode | Byte | Action |
|-|-|-|
| `ne` | `0B` | If `val` not equal `prm`, set `val` to `1`. Else set `val` to `0`. |
| `lt` | `0C` | If `val` less than `prm`, set `val` to `1`. Else set `val` to `0`. |
| `slt` | `0D` | If `val` as signed less than `prm` as signed, set `val` to `1`. Else set `val` to `0`. |

## Condition Jump

| Opcode | Byte | Action |
|-|-|-|
| `cnd` | `0E` | If `val` is not `0`, copy `prm` to `tmp[0]`. |

## Memory Operation

| Opcode | Byte | Action |
|-|-|-|
| `ld` | `0F` | Set `val` to `ram[val]`. |
| `str` | `10` | Set `ram[val]` to `prm`. |
| `lds` | `11` | Set `val` to `ram[val..val+1]`. |
| `strs` | `12` | Set `ram[val..val+1]` to `prm`. |

## Information Query

| Opcode | Byte | Action |
|-|-|-|
| `inf` | `13` | Use `val` to query information. |

## System Operation

| Opcode | Byte | Action |
|-|-|-|
| `sys` | `14` | Execute system operation, system operation defined from designer. |