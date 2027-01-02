# regalloc

[English](README.md) | 简体中文

纯 MoonBit 实现的 ISA 无关 SSA（带 block params）线性扫描寄存器分配器，内置独立的符号化 CFG 验证器。支持活跃性分析、支配树、rematerialization、live-range splitting、parallel moves 与 Graft 类型化目标包。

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
| `graft-contrib/regalloc` | 核心 CFG 分配器，涵盖活跃性、支配树、splitting、rematerialization、parallel moves 与验证器 |
| `graft-contrib/regalloc/typed` | Graft `RegTarget`/`RegFunction` traits、定长 `RegSet[N]` bitset 与机器描述符校验 |
| `graft-contrib/regalloc/isa` | Graft 分 bank 类型安全 IR 构建器（`TypedVReg[B]`）、bank row 配置与 `allocate_isa` 特化 |
| `graft-contrib/regalloc/isa/abi` | Graft `TargetIsa` 与 `RegFunctor` traits，内置 `X86_64Isa`（`SysV`/`Win64`）与 `AArch64Isa`（`Aapcs64`） |

## Usage

### Typed Targets

`regalloc/typed` 在编译期检查定长 `RegSet[N]` 的寄存器索引边界，并按具体 `RegTarget` 与验证标志特化 `allocate_for_target`：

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

`regalloc/isa` 在编译期隔离整数、浮点与向量寄存器（`TypedVReg[B]`、`TypedPReg[B]`），并支持按目标 ISA 特化分配：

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

`regalloc/isa/abi` 通过 `TargetIsa` 与 `RegFunctor` 将通用物理寄存器解码为目标架构寄存器与助记符：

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

根包 `graft-contrib/regalloc` 启用了 `mbt_compat = "strict"`，可直接在标准 `.mbt` 中通过 `moon add graft-contrib/regalloc` 使用，零 Graft 依赖：

```mbt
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
