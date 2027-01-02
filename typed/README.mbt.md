# regalloc/typed

Graft-only typed register allocation over `graft-contrib/regalloc` with target traits, fixed-capacity register bitsets, and machine descriptor checks.

- `RegTarget` (`X86_64Target`, `AArch64Target`, `RiscV64Target`) and `RegFunction` (`SsaFunc`) drive specialized `allocate_for_target` and `allocate_target_matrix` calls.
- `RegSet[N]` checks bank capacity (`1 <= N <= 256`) and constant register indices at compile time over fixed-word `UInt64` bitmasks.
- `validate_machine_struct` and `allocate_machine_struct` check capacity bounds, scratch disjointness, pool uniqueness, and caller-saved subsets.

## Usage

```gmbt
let mask : @typed.RegSet[16] = @typed.regset_empty[16]()
  |> @typed.regset_with_const[16, 0]
  |> @typed.regset_with_const[16, 3]
let regs = @typed.regset_to_array[16](mask) // [0, 3]

let b = @regalloc.ProgramBuilder::new()
let bb = b.new_block()
let v0 = b.new_int()
let _ = b.emit(bb, [@regalloc.Operand::def_any(v0)])
let _ = b.emit(bb, [@regalloc.Operand::use_any(v0)])

let func = @typed.SsaFunc::new("demo", b.build())
let target = @typed.RiscV64Target::new()
let res = @typed.allocate_for_target[@typed.RiscV64Target, @typed.SsaFunc, true](
  target,
  func,
)
// res.target_name == "riscv64-lp64d", res.total_spills() == 0
```
