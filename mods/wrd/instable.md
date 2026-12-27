# NamuhIma Technology I1225-X Instruction Set Architecture Word Support Module Insturction Table

> All operations are **little-endian**. 

| Opcode | Byte | Action |
|-|-|-|
| `ldw` | `13` | Set `val` to `ram[val..val+3]`. |
| `strw` | `14` | Set `ram[val..val+3]` to `prm`. |
| `witw` | `15` | Repeat read `ram[val..val+3]` until `ram[val]` equals `prm`.  |