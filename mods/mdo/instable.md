# NamuhIma Technology I1225-X Instruction Set Architecture Multiply & Divide Operation Module Insturction Table

> All operations are **little-endian**.

| Opcode | Byte | Action |
|-|-|-|
| `mul` | `17` | Perform multiplication with `val` and `imm`, and store the result in `val`. |
| `div` | `18` | Perform division using `val` and `imm`, and store the result in `val`. |
| `rem` | `19` | Perform an unsigned remainder with `val` and `imm`, and store the result in `val`. |