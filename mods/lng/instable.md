# NamuhIma Technology I1225-X Instruction Set Architecture Long Support Module Insturction Table

> All operations are **little-endian**.

| Opcode | Byte | Action |
|-|-|-|
| `ldl` | `15` | Set `val` to `ram[val..val+7]`. |
| `strl` | `16` | Set `ram[val..val+7]` to `prm`. |