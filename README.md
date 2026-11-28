# ghidra-saffron

Ghidra processor module for the **Saffron ISA 2026.6.2**: a 64-bit little-endian
VLIW architecture with 256-bit bundles. It provides disassembly, p-code semantics
(decompiler and emulator), a calling convention, and Yardland platform symbols.

The emulator source is the reference: `yardland/src/{types.h,cpu.h,cpu.cc}` in the
[saffron](https://github.com/saffronisa/saffron) project. The spec is
differentially tested against it (see [Verification](#verification)).

## Install

Requires Ghidra 11.x or later (tested on 12.2).

```sh
# link (or copy) this repo into Ghidra as a processor module
ln -s "$PWD" "$GHIDRA_INSTALL_DIR/Ghidra/Processors/Saffron"
# optional: precompile; Ghidra also compiles saffron.sla on first use
(cd data/languages && "$GHIDRA_INSTALL_DIR/support/sleigh" saffron.slaspec)
```

Import a raw image with the **Raw Binary** loader and language
`Saffron:LE:64:default`. For GLaBIOS, set the base address to `0xF0000`. The
`RESET` entry point there is created automatically.

## Model

**One Ghidra instruction is one 32-byte bundle.**

| Bytes | Content |
|-------|---------|
| 0–6   | slot 0, control (`op \| reg \| target32`) |
| 7–27  | slots 1–3, ALU/memory (`op \| rd \| rs1 \| rs2 \| rf_sel \| imm24 \| size`) |
| 28–31 | header (`DEP \| SLOT_EN \| PRED \| XFLAGS`) |

Slots execute in the order 1 → 2 → 3 → 0, and each slot sees earlier slots'
results. The p-code is emitted in that order. Disabled slots (`SLOT_EN` bit
clear) are neither shown nor executed. A non-zero `PRED` skips the whole bundle
when that register is zero.

Listing format:

```
call    fdc_fifo_write                       ; one active slot: shown natively
{ cmp r11, r0 | beq LAB_000f1420 }           ; several slots, in execution order
pred r5 { add r3, r3, #0x1 }                 ; predicated bundle (vasm `pred rN`)
nop                                          ; no slots enabled
```

Size suffixes follow vasm: `.8`, `.16`, `.32`; 64-bit ALU ops have no suffix,
while loads and stores always show their width (`ld.64`). `r0` reads as zero.

The root constructors in `data/languages/saffron_bundle.sinc` cover every
`SLOT_EN` mask, predicated or not. That file is **generated**; regenerate it
with `python3 scripts/gen_bundle_sinc.py`.

### Calling convention (`saffron.cspec`)

`r1` holds the return address (`call` writes it; nothing is pushed). `r2` is the
stack pointer and grows down. Arguments and the return value are in `r3`–`r7`.
`r16`–`r23` are callee-saved.

### Side effects modelled as p-code ops

`trap`, `syscall`, `halt`, `fence`, `icache_flush`, `icache_invalidate`,
`dcache_flush`, `tlb_invalidate`, `dma_start`, `dma_wait` and `illegal_opcode`.
`iret`/`sysret` are fully modelled: they restore PC, FLAGS and r1–r4 from the
trap frame at `0xFFF000`.

## Limitations

- **Unaligned branch targets.** Fetch reads the bundle at `PC & ~31`, so the spec
  aligns branch targets the same way. Yardland keeps the low PC bits, and a
  *relative* branch taken from an unaligned PC can resolve differently. This
  only happens when code jumps to an unaligned label.
- **Ghidra's C++ SLEIGH engine is not supported.** That engine is used by the
  standalone decompiler and rz-ghidra, and it caps instructions at 16 bytes.
  Ghidra itself uses the Java engine, which has no such limit.
- **`fcvtf` of NaN or out-of-range values** is unspecified by the ISA. Ghidra's
  emulator saturates; Yardland returns `0x8000000000000000`.
- The vector ops `0x70`–`0x73` are reserved and decode as `invalid`, matching
  Yardland, which raises ILL_OPCODE for them.

## Verification

`test/run_tests.sh` runs four checks:

1. **SLEIGH compile**, with no errors.
2. **Decode check.** `refdecode.py` is an independent port of Yardland's
   `fetch_and_decode()`. Its output is diffed against Ghidra's disassembly of
   random bundles covering every opcode form, and of the GLaBIOS image.
3. **Differential semantics.** Random bundles run on the **real Yardland CPU**
   (`yl_runner.cpp`, linked against `libsaffron_cpu.a`) and in **Ghidra's p-code
   emulator** (`GhidraRunner.java`). Registers, flags, PC and memory are
   compared. Every mismatch must be attributed to a known cause by `compare.py`,
   otherwise the run fails.
4. **Analysis smoke test.** GLaBIOS is auto-analysed and every function is
   decompiled.

```sh
GHIDRA_INSTALL_DIR=~/ghidra_12.2_PUBLIC \
YARDLAND_BUILD=../yardland/build \
test/run_tests.sh 3000
```

### Yardland bugs found by the differential test

These are emulator bugs, not spec bugs. `compare.py` recognises them so they don't
hide new regressions:

- An L1-D cache **access that crosses a 64-byte line** reads past the line buffer
  and returns garbage. This affects `ld`, `lds`, `cas` and `fld`.
- **64-bit `add`/`addc` never set CF.** The carry test `(ra + rb) > MASK` can't
  be true when the mask is all ones.
- **Same-bundle write-after-write.** Intra-bundle forwarding can write an older
  slot's value back over a newer write to the same register before the control
  slot runs.
