# regalloc/isa/abi

Graft-only `TargetIsa` and `RegFunctor` traits for `graft-contrib/regalloc`, with built-in `X86_64Isa` (`SysV` / `Win64`) and `AArch64Isa` (`Aapcs64`) register environments.

- `TargetIsa` binds `Func`, `PReg`, `RegClass`, and `ABI` for built-in and custom target ISAs.
- `allocate_target` runs allocation (with optional verification) and decodes physical registers into the target's `PReg` type.
- `RegFunctor` (`remap_regs`) maps physical registers across `RegAssignment`, `Option`, and `Array`.

## Usage

```gmbt
let b = @regalloc.ProgramBuilder::new()
let bb = b.new_block()
let x = b.new_int()
let y = b.new_int()
let _ = b.emit(bb, [@regalloc.Operand::def_any(x)])
let _ = b.emit(bb, [@regalloc.Operand::def_any(y)], is_call=true)
let _ = b.emit(bb, [@regalloc.Operand::use_any(x), @regalloc.Operand::use_any(y)])
let prog = b.build()

let x86 = @abi.X86_64Isa::new()
let res = @abi.allocate_target(x86, @abi.SysV, @abi.X86Func::new("demo", prog))
let x_reg = @abi.inst_isa_preg(x86, res, bb, 2, 0)

let ra : @abi.RegAssignment[@regalloc.PReg] = @abi.Phys(@regalloc.PReg::int(3))
let mapped = @abi.remap_regs(ra, fn(p) { x86.decode(p) }) // Phys(X86PReg::rbx())
let names = @abi.remap_regs(
  [@abi.X86PReg::rax(), @abi.X86PReg::rbx()],
  fn(r) { r.mnemonic() },
) // ["rax", "rbx"]
```
