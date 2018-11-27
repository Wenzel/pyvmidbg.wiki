# GDB Remote Serial Protocol implementation status

[Protocol documentation](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html)

A stub is required to support the `g`, `G`, `m`, `M`, `c`, and `s` commands.

All other commands are optional.

- [X] `NoAckMode`
- [X] `H` set thread id (_deprecated_)
- [ ] `p` read registers
- [ ] `P` write register
- [X] `g` read registers
  - [ ] miss segment registers
  - [ ] check other registers ? MSR ?
- [X] `G` write registers
  - [ ] miss segment registers
  - [ ] check other registers ? MSR ?
- [X] `m` read memory
  - [ ] partial read
- [X] `M` write memory
  - [ ] partial write
- [X] attach
- [X] detach
  - [ ] detect pid, throw error
- [X] `c` continue execution (_deprecated_)
  - [ ] continue @addr
- [X] breakin
- [X] `s` singlestep (_deprecated_)
  - [ ] continue @addr
- [X] `zt` remove break/watchpoint
- [X] `Zt` insert break/watchpoint