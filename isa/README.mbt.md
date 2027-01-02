# regalloc/isa

Graft-only bank-typed IR builder, register-bank row configs, and ISA specialization over `graft-contrib/regalloc`.

- Separates register banks at compile time with `TypedVReg[B]`, `TypedPReg[B]`, `TypedSpill[B]`, `TypedLoc[B]`, and `BankConfig[B]`.
- `allocate_isa[I, VERIFY]` specializes both the target ISA and verification flag at compile time.
- Threads `TypedIrBuilder` and active `@regalloc.BlockId` via `using` / `given` or explicit trailing arguments.

## Usage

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
  @abi.Win64,
  @abi.X86Func::new("demo_win64", prog),
)

let row = @isa.x86_64_bank_row(@abi.SysV)
let banked = @isa.allocate_banked_row[
  #(
    gpr : @isa.BankConfig[@isa.GprBank],
    fpr : @isa.BankConfig[@isa.FprBank],
    vec : @isa.BankConfig[@isa.VecBank],
  ),
](row, prog)
```
