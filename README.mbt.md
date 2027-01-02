# regalloc

English | [简体中文](README.zh-CN.md)

ISA-independent SSA-with-block-params linear-scan register allocator in pure MoonBit with an independent symbolic CFG verifier. Supports liveness analysis, dominators, rematerialization, live-range splitting, parallel moves, and Graft typed target packages.

## Contents

- [Install](#install)
- [Packages](#packages)
- [Usage](#usage)
  - [Typed Targets](#typed-targets)
  - [Banked IR](#banked-ir)
  - [Target ABI](#target-abi)
- [Pure MoonBit](#pure-moonbit)

## Install

```bash
graft add graft-contrib/regalloc
```

## Packages

| Package | Role |
|---|---|
| `graft-contrib/regalloc` | Core CFG allocator with liveness, dominators, splitting, rematerialization, parallel moves, and verifier |
| `graft-contrib/regalloc/typed` | Graft `RegTarget`/`RegFunction` traits, fixed-capacity `RegSet[N]` bitsets, and machine descriptor checks |
| `graft-contrib/regalloc/isa` | Graft bank-typed IR builder (`TypedVReg[B]`), bank row configs, and `allocate_isa` specialization |
| `graft-contrib/regalloc/isa/abi` | Graft `TargetIsa` and `RegFunctor` traits with `X86_64Isa` (`SysV`/`Win64`) and `AArch64Isa` (`Aapcs64`) |

## Usage

### Typed Targets

`regalloc/typed` checks fixed-capacity `RegSet[N]` indices at compile time and specializes `allocate_for_target` over concrete `RegTarget` and verification flags:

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

### Banked IR

`regalloc/isa` separates integer, floating-point, and vector registers at compile time (`TypedVReg[B]`, `TypedPReg[B]`) and specializes target ISA allocation:

```gmbt
given ir : @isa.TypedIrBuilder = @isa.TypedIrBuilder::new()
given _bb : @regalloc.BlockId = @isa.new_block()
let g : @isa.TypedVReg[@isa.GprBank] = @isa.new_vreg()
let f : @isa.TypedVReg[@isa.FprBank] = @isa.new_vreg()
let _ = @isa.emit_ops([
  @isa.def_fixed(g, @isa.TypedPReg::new(0)),
  @isa.def_fixed(f, @isa.TypedPReg::new(0)),
])
let _ = @isa.emit_ops([@isa.use_reg(g), @isa.use_reg(f)])
let prog = @isa.build_program()

let x86 = @abi.X86_64Isa::new()
let res = @isa.allocate_isa[@abi.X86_64Isa, true](
  x86,
  @abi.SysV,
  @abi.X86Func::new("demo", prog),
)
```

### Target ABI

`regalloc/isa/abi` decodes generic physical registers into target-specific mnemonics with `TargetIsa` and `RegFunctor`:

```gmbt
let x86 = @abi.X86_64Isa::new()
let ra : @abi.RegAssignment[@regalloc.PReg] = @abi.Phys(@regalloc.PReg::int(3))
let decoded = @abi.remap_regs(ra, fn(p) { x86.decode(p) }) // Phys(X86PReg::rbx())

let names = @abi.remap_regs(
  [@abi.X86PReg::rax(), @abi.X86PReg::rbx()],
  fn(r) { r.mnemonic() },
) // ["rax", "rbx"]
```

## Pure MoonBit

The root `graft-contrib/regalloc` package enforces `mbt_compat = "strict"` and works directly in standard `.mbt` with `moon add graft-contrib/regalloc`:

```mbt nocheck
let r0 = @regalloc.PReg::int(0)
let r1 = @regalloc.PReg::int(1)
let env = @regalloc.MachineEnv::new(
  preferred_int=[r0],
  non_preferred_int=[r1],
  preferred_float=[],
  non_preferred_float=[],
  caller_saved_int=[r0],
  caller_saved_float=[],
  scratch_int=@regalloc.PReg::int(2),
  scratch_float=@regalloc.PReg::float(0),
)

let b = @regalloc.ProgramBuilder::new()
let entry = b.new_block()
let hdr = b.new_block()
let init = b.new_int()
let acc = b.add_block_param(hdr, @regalloc.Int)
let next_acc = b.new_int()
let _ = b.emit(entry, [@regalloc.Operand::def_any(init)])
b.branch(entry, hdr, args=[init])
let _ = b.emit(hdr, [
  @regalloc.Operand::use_any(acc),
  @regalloc.Operand::def_reuse(next_acc, 0),
])
b.branch(hdr, hdr, args=[next_acc])

let out = @regalloc.allocate_and_verify(b.build(), env)
// out.total_spills() == 0, out.edge_moves[hdr.id][0].length() == 0
```
