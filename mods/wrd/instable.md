# NamuhIma Technology I1225-X Instruction Set Architecture Word Support Module Insturction Table

> All operations are **little-endian**. 

| Opcode | Byte | Action |
|-|-|-|
| `ldw` | `15` | Set `val` to `ram[val..val+3]`. |
| `strw` | `16` | Set `ram[val..val+3]` to `prm`. |
| `witw` | `17` | Repeat read `ram[val..val+3]` until `ram[val]` equals `prm`.  |