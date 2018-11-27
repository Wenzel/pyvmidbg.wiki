# GDB Remote Serial Protocol implementation status

[Protocol documentation](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html)

A stub is required to support the `g`, `G`, `m`, `M`, `c`, and `s` commands.

All other commands are optional.

- [X] `H` set thread id
- [X] `NoAckMode`
- [ ] `p` read registers
- [ ] `P` write register
- [X] `g` read registers
- [X] `G` write registers
    pas de support des autre registres (segment registers, msr)
- [X] `m` read memory
- [X] `M` write memory
- [X] attach
- [X] detach
- [X] `c` continue execution
- [X] breakin
- [X] `s` singlestep
- [X] `zt` remove break/watchpoint
- [X] `Zt` insert break/watchpoint