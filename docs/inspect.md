# inspect

`shckit inspect --entry LABEL [--end LABEL] [--sz 0|1] [--all] FILE` looks in one function of a text for a witness: a pattern no Dreamcast SHC compiler is known to write from C. The pattern is an instruction, its operands or where it stands, or a use of R15. The claim is about a whole function as SHC wrote it, outside inline text, the assembly SHC copies from `#pragma inline_asm` and `#pragma asm`. Only the caller can establish that the input is one ([input provenance](#input-provenance)). inspect doesn't modify files.

**Contents:** [the function](#the-function), [what it reports](#what-it-reports), [exit status](#exit-status), [what a witness claims](#what-a-witness-claims), [input provenance](#input-provenance), [the rules](#the-rules), [the stack rule](#the-stack-rule), [limits](#limits), [evidence](#evidence).

For example, `x.src` holds four short functions:

<!-- example kinds: input x.src -->
```
_cache:
          OCBI        @R4
          RTS
          NOP
_first:
          MOV.L       @(0,R4),R0
          RTS
          NOP
_pop:
          MOV.L       @R15+,R1
          RTS
          ADD         R1,R0
_call:
          STS.L       PR,@-R15
          BSR         _pop
          NOP
          LDS.L       @R15+,PR
          RTS
          NOP
```

<!-- example kinds: run -->
```sh
build/shckit inspect --entry _cache --end _first x.src
build/shckit inspect --entry _first --end _pop x.src
build/shckit inspect --entry _pop --end _call x.src
build/shckit inspect --entry _call x.src
```

<!-- example kinds: output -->
```
x.src:2: _cache: opcode: cache-line
x.src:6: _first: operand: zero-displacement
x.src:12: _pop: abi: return-above-entry (SP +4)
x.src:13: _call: none
x.src:15: _call: incomplete: call
```

- `_cache` holds `OCBI`, which no SHC release is known to write.
- `_first` loads through `@(0,R4)`, which SHC is known to write only as `@R4`.
- `_pop` pops a word it never pushed, so it returns with R15 4 bytes above its entry value. No compile of C found so far does that, and the [frame argument](#return-above-entry-and-return-below-entry) that would rule it out for SHC 5.0 R10 is unfinished.
- `_call` shows no witness, but [the stack rule](#the-stack-rule) can't follow a call and stopped at line 15, so `none` says nothing past that line for the rules that follow its paths. The rules that scan read every instruction, reached or not ([the rules](#the-rules)). That command exits 3, for the limit, and the others exit 0. Without `--end`, `_call` runs to the end of the text.

## The function

`--entry` and `--end` name labels, each defined once in the text. The function runs from the entry's line up to the end's, which it doesn't include. The entry's line is a label or an instruction in a code section. Without `--end`, the function runs to the end of the entry's `.SECTION` block: up to the next `.SECTION` or `.END` line, or to the text's end. That is the rest of the block, not the rest of the function, so give `--end` when another function follows in it.

inspect takes these bounds on trust ([input provenance](#input-provenance)). A label below the entry starts no other function, and a branch to it stays in this one.

`--sz` gives FPSCR.SZ at the entry ([without --sz](#without---sz), [FIPR's loads](#fiprs-loads)), and `--all` reports every witness ([what it reports](#what-it-reports)).

**Lines control passes** run nothing: blanks, comments, labels, `.EXPORT`, `.IMPORT`, `.EQU` and `.ASSIGN` lines, and the continuations of any of these.

### Names

Within the text, inspect resolves a name at the line that uses it, as asmsh does:

- A `?label` means its first definition in the line's block. A block runs from a `.SECTION` line, or from the first definition of a name other than a `?label`, alone or on an instruction or data, up to the next such line.
- Any other name means its first definition in the whole text. Where that is an `.ASSIGN`, it means the last `.ASSIGN` of it at or above the line, in any section, since asmsh redefines the name at each one.
- asmsh ignores the other definitions, with warning 801.
- A label on a directive other than data, `.POOL`, `.EQU` and `.ASSIGN` defines nothing, nor does a `?label` on `.EQU` or `.ASSIGN`.
- Nor does a name asmsh refuses: one with a `.` or with a `?` past its first character, a `?label` over 16 characters, and `?` or `$` alone.

## What it reports

inspect first checks the text as [check](check.md) does. If check refuses the text, inspect prints check's findings instead. R10's `-debug` text is one it refuses: check can't read the `.LINE` lines R10 writes there.

Otherwise one line names the witness and its line, or `none` and the entry's line, and one more names the limit, if inspect met one. A `return-above-entry` or `return-below-entry` witness names R15's offset after its line, a `small-constant` or `integer-constant` one its constant, a `fipr-unloaded` one the registers its function doesn't load, and a `fipr-shared` one those it loads too seldom:

```
x.src:3: _f: abi: return-above-entry (SP +8)
x.src:5: _f: operand: small-constant (#-1)
x.src:9: _f: operand: fipr-unloaded (FR3 FR7)
x.src:1: _f: none
x.src:4: _f: incomplete: call
```

`none` means no rule matched; it doesn't establish that SHC compiled the function from C. inspect knows a few rules, and a [limit](#limits), a place it can't see past, can hide what they would find. A witness holds even when inspect also reports a limit.

With several witnesses, inspect reports one. It prefers an opcode witness to an operand witness, and an operand witness to an ABI one. Within a kind it takes the earliest line, then the rule listed first in the [rules table](#the-rules). Of several limits it reports the one on the earliest line. On one line it prefers `continued`, then `pool-word`, then a limit from `integer-constant`, then one from the stack rule.

With `--all`, inspect reports every witness, a line each: each rule's at each line where the rule finds one. They come in line order, and at one line in the rules table's order. With no witness, inspect prints `none`. The limit follows as without `--all`, one at most. For `y.src`:

<!-- example all: input y.src -->
```
_f:
          MOV.L       @(0,R4),R0
          SETT
          MOV.L       @R15+,R1
          RTS
          ADD         #4,R15
```

<!-- example all: run -->
```sh
build/shckit inspect --entry _f y.src
build/shckit inspect --entry _f --all y.src
```

<!-- example all: output -->
```
y.src:3: _f: opcode: sett
y.src:2: _f: operand: zero-displacement
y.src:3: _f: opcode: sett
y.src:6: _f: abi: return-above-entry (SP +8)
```

Without `--all`, inspect reports the opcode witness on line 3, which outranks the operand witness above it. The pop on line 4 takes R15 4 bytes above the entry, which shows nothing by itself, and the slot on line 6 leaves it 8 bytes above, a `return-above-entry` witness.

### Exit status

- **0** an inspection that met no limit, witness or not;
- **1** a text whose contents shckit refuses: one its reader refuses, or one check refuses;
- **2** a command-line, I/O or memory error; an `--entry` or `--end` label the text doesn't define, or defines twice; or a function inspect can't take: an `--end` at or above the entry, or an entry that isn't a label or an instruction in a code section;
- **3** an inspection that met a limit, witness or not.

## What a witness claims

A witness says one thing: no SHC compiler of the family is known to write this pattern from C. A text comes with no release or code mode to ask about, so inspect takes neither. A rule stands only while no release is known to write its witness from C, under `-code=machinecode` or `-code=asmcode`: it rests on the union of everything known.

The family is the SHC the Dreamcast's SDKs shipped: 5.0 and 5.1, and 6.0 AD, whose back end is 5.1 R13's. Later SHC is outside the claim: from 7.0 it has builtins for `SWAP` and for a 64-bit product.

"Not known" is weaker than "can't". For most rules, SHC's stages were read in one or two releases, and the others only compiled C. Some releases were neither read nor compiled ([release coverage](inspect-evidence.md#release-coverage)). The rules still cover texts from those releases.

A counterexample is C that any release of the family compiles to a rule's witness, outside inline text. It refutes the rule, which is then dropped, or narrowed to what stays true.

## Input provenance

inspect doesn't establish where its input came from. To draw a conclusion about origin from a witness, the caller needs to know:

| input | what the caller must know | what depends on it |
|---|---|---|
| the function's bounds | where the function starts and ends, and that calls enter it only at its entry | The stack rule's witnesses rest on the entry. `fipr-unloaded` and `fipr-shared` count over the lines given. Lines that begin below the function's entry can show either rule's witness. Lines past its end can hide either witness, or show `fpscr-save`'s or `fipr-shared`'s ([FIPR's loads](#fiprs-loads), [fpscr-save](#fpscr-save)). |
| inline text | which lines are inline text, which SHC copies from `#pragma inline_asm` and `#pragma asm` into `-code=asmcode` text as written | Inline text is outside the claim. A witness at a line SHC compiled from C can still depend on inline text. In a text drop-inline-align has patched, that can be an `FSCHG` below an inline branch ([fschg-slot](#fschg-slot)) or a line after an inline `FSCHG` ([after FSCHG](#after-fschg)). In any text, a `fipr-shared` count can take in an inline body's `FIPR`s ([FIPR's loads](#fiprs-loads)). |
| the inter-module optimizer | for a text written from a linked image, that no link under 5.1's `-optimize=same_code` rewrote the module | In such a module `fipr-unloaded`, `fipr-shared` and `pr-save-below-branch` show their witness from C alone. No other rule showed one in the modules tried ([evidence](inspect-evidence.md#the-inter-module-optimizer)). |
| labels written from bytes | in a text someone wrote from an object's or an image's bytes, where the writer put labels, a function entry's among them | `pr-save-below-branch` ends its run at a label, so a label left out can make its witness ([labels](#pr-save-below-branch)). `small-constant` and `integer-constant` show the limit `pool-word` in place of their witness where a label names a pool word's run of data ([constants](#constants)). The other rules' witnesses are in what the bytes hold. |
| pool words written from bytes | which pool words SHC wrote as a symbol or a difference of symbols | Such a word can hold any number once linked. Written as its number, it is outside `small-constant`'s and `integer-constant`'s evidence ([constants](#constants)). |

## The rules

| rule | kind | witness | |
|---|---|---|---|
| `rotcl`, `rotcr`, `swap` | opcode | `ROTCL`, `ROTCR`, `SWAP.B`, `SWAP.W` | [evidence](inspect-evidence.md#rotcl-rotcr-and-swap) |
| `dmuls`, `dmulu` | opcode | `DMULS.L`, `DMULU.L` | [evidence](inspect-evidence.md#dmuls-and-dmulu) |
| `movca` | opcode | `MOVCA.L` | [evidence](inspect-evidence.md#movca-and-cache-line) |
| `cache-line` | opcode | `OCBI`, `OCBP`, `OCBWB` | [evidence](inspect-evidence.md#movca-and-cache-line) |
| `sett` | opcode | `SETT` | [evidence](inspect-evidence.md#sett) |
| [`cmp-str`](#cmp-str) | opcode | `CMP/STR` | [evidence](inspect-evidence.md#cmp-str) |
| `fipr-registers` | operand | `FIPR` other than `FIPR FV4,FV0` | [evidence](inspect-evidence.md#fipr-registers-ftrv-registers-and-fsca-registers) |
| [`fipr-unloaded`](#fipr-unloaded) | operand | `FIPR FV4,FV0` where at least one of FR0 to FR7 has no load anywhere in the function | [evidence](inspect-evidence.md#fipr-unloaded-and-fipr-shared) |
| [`fipr-shared`](#fipr-shared) | operand | `FIPR FV4,FV0` after the function's first c of them in the order of the text, where one of FR0 to FR7 has c ≥ 1 loads in the function | [evidence](inspect-evidence.md#fipr-unloaded-and-fipr-shared) |
| `ftrv-registers` | operand | `FTRV` other than `FTRV XMTRX,FV0` | [evidence](inspect-evidence.md#fipr-registers-ftrv-registers-and-fsca-registers) |
| `fsca-registers` | operand | `FSCA` other than `FSCA FPUL,DR0` | [evidence](inspect-evidence.md#fipr-registers-ftrv-registers-and-fsca-registers) |
| [`small-constant`](#constants) | operand | a `MOV.L` of a [constant](#constants) from −128 to −1 | [evidence](inspect-evidence.md#small-constant) |
| [`integer-constant`](#integer-constant) | operand | a `MOV.L` of a [constant](#constants) from 0 to 32767 or from −32768 to −129, used as an integer | [evidence](inspect-evidence.md#integer-constant) |
| [`zero-displacement`](#zero-displacement) | operand | a `MOV.B`, `MOV.W` or `MOV.L` through `@(0,Rn)` | [evidence](inspect-evidence.md#zero-displacement) |
| [`fschg-slot`](#fschg-slot) | operand | an `FSCHG` in the delay slot of `RTS`, `RTE`, `BRA`, `BRAF`, `JMP`, `BSR`, `BSRF`, `JSR`, `BT/S` or `BF/S` | [evidence](inspect-evidence.md#fschg-slot) |
| [`fschg-pairs`](#fschg-pairs) | operand | an `FMOV` between memory and FR8, FR10, FR12, FR14 or DR8 to DR14, at an odd [count](#after-fschg) of `FSCHG`s | [evidence](inspect-evidence.md#fschg-pairs) |
| [`fschg-dt`](#fschg-dt) | operand | a `DT` at an odd [count](#after-fschg) of `FSCHG`s | [evidence](inspect-evidence.md#fschg-dt) |
| [`fschg-stores`](#fschg-stores) | operand | an `FMOV` to memory from FR4, FR6, DR4 or DR6, at an odd [count](#after-fschg) of `FSCHG`s | [evidence](inspect-evidence.md#fschg-stores) |
| [`fschg-register-moves`](#fschg-register-moves) | operand | an `FMOV` between two FPU registers, at an odd [count](#after-fschg) of `FSCHG`s | [evidence](inspect-evidence.md#fschg-register-moves) |
| [`stack-written`](#stack-written) | abi | a write to R15 other than a push's or pop's address, `ADD`, `SUB`, `MOV R14,R15` and the stack switch | [evidence](inspect-evidence.md#stack-written) |
| [`fpscr-save`](#fpscr-save) | abi | `STS.L FPSCR,@-R15` or `LDS.L @R15+,FPSCR`, in a function that holds an `RTS` | [evidence](inspect-evidence.md#fpscr-save) |
| [`pr-save-below-branch`](#pr-save-below-branch) | abi | `STS.L PR,@-R15` in the [run](#pr-save-below-branch) below a `BT` or `BF`, or below the slot of a `BT/S` or `BF/S` | [evidence](inspect-evidence.md#pr-save-below-branch) |
| [`return-above-entry`](#return-above-entry-and-return-below-entry) | abi | R15 above its value at the entry, after the slot of an `RTS` or `RTE` the stack rule reaches | [evidence](inspect-evidence.md#return-above-entry) |
| [`return-below-entry`](#return-above-entry-and-return-below-entry) | abi | R15 below its value at the entry, after the slot of an `RTS` the stack rule reaches | [evidence](inspect-evidence.md#return-below-entry) |

A rule whose name isn't linked is whole in its row. What a [limit](#limits) can hide depends on how a rule reads the function, and `integer-constant` reads it in two of these ways:

- **A scan.** Every rule but the six of the entry walk reads each instruction of the function in a code section, reached or not, as check reads it: in any case and with the sizes asmsh takes. Data, comments and the lines past `.END`, which check passes only blank or commented, hold none. `fschg-slot` and `pr-save-below-branch` also read the lines above the instruction, `fpscr-save` looks for an `RTS` anywhere in the function, and `fipr-unloaded` and `fipr-shared` count over the whole function.
- **The entry walk.** `return-above-entry`, `return-below-entry`, `fschg-pairs`, `fschg-dt`, `fschg-stores` and `fschg-register-moves` find their witnesses on the lines [the stack rule](#the-stack-rule) reaches from the entry.
- **The load walk.** From each load its scan finds, `integer-constant` follows the stack rule's paths, past calls too.

`PREF`, `LDC` and `STC` of a control register, `FRCHG` and `FSCHG` show nothing by themselves: R10 writes each of them for a builtin, and R32 each but `FSCHG`. An `FSCHG` shows something by where it stands ([fschg-slot](#fschg-slot)) or by what follows it ([after FSCHG](#after-fschg)). [What has no rule](inspect-evidence.md#what-has-no-rule) says what else has no rule, and why.

### cmp-str

An instruction whose mnemonic is `CMP/STR` is a `cmp-str` witness at its line, whichever two registers it names, with its size, `CMP/STR.L`, or without. The rule reads the mnemonic of each instruction of the function, reached or not, and nothing more: no operand, no line around it and no name. So a data word of the instruction's form, such as `.DATA.W H'212C`, which SHC writes for a 16-bit constant and in a switch table, shows nothing. Nor does a call of the runtime's `__quick_strcmp1` or `__slow_strcmp1`, or of another routine that holds the instruction.

### FIPR's loads

`fipr-unloaded` and `fipr-shared` read `FIPR FV4,FV0` and count the function's loads of FR0 to FR7, the registers it reads. `fipr-registers` takes a `FIPR` with other operands, and these two rules don't count it.

**A load of FRn** is an `FMOV` from memory, `@Rm`, `@Rm+` or `@(R0,Rm)`, into FRn, with a size or without, anywhere in the function's code, reached or not:

- A load of DRn is one of FRn and of FRn+1, and a load of XDn one of FRn+1: `FMOV @Rm+,XD2` and `FMOV.S @Rm+,FR3` are one word, which with SZ 0 moves FR3.
- `FMOV.S @Rm+,FR2` and `FMOV @Rm+,DR2` are one word, which with SZ 1 moves the pair. So a load of FR0, FR2, FR4 or FR6 counts for the register above it too under `--sz 1`, or in a function that holds an `FSCHG` or a write of FPSCR, `LDS Rm,FPSCR` or `LDS.L @Rm+,FPSCR`, anywhere. Otherwise it counts as written. For these two rules a missing `--sz` is `--sz 0`: unlike [the stack rule](#without---sz), they don't run under both. R10's template loads four pairs between two `FSCHG`s, and a text written from bytes may spell them as singles.
- The memory can be a literal pool, a frame slot or the stack, and an `FMOV` with a continuation below it, which inspect can't read, counts as a load of each register. Each of these errs toward no witness.

**The count is the function's.** It is no reaching-load analysis: the rules follow no path, and they don't ask where a load stands, above the `FIPR` or below. Nor do they ask what filled a register in place of a load: `FLDI0`, `FSUB`, `FLOAT`, a move from another register, or nothing, so that the `FIPR` reads it as the caller left it.

**The count needs the function's lines whole.** It counts over [the function's lines](#the-function), so lines that hold less than the function, or more, change it:

- Lines that begin below the entry can leave its loads out. For `void r_two(float *a, float *b, int k) { if (k) { _builtin_fipr(a, b); return; } _builtin_fipr(b, a); }`, 5.0 R26 puts each arm's loads above one `FIPR` under the label `L354`. Read from `_r_two`, the function shows nothing; read from `L354`, it shows `fipr-unloaded`'s witness, naming all eight registers, for code SHC compiled from C ([evidence](inspect-evidence.md#fipr-unloaded-and-fipr-shared)). inspect can't tell `L354` from a function's entry: it reads no label's name, SHC starts a static function at such a label too, and the function above can branch to that one or run into it. So the rules take the entry on trust, and inspect neither refuses such lines nor marks them.
- Lines that run past the function's end, as they do without `--end`, take in each function below: its loads, its `FIPR`s, and any `FSCHG` or write of FPSCR, with which each load of FR0, FR2, FR4 and FR6 among the lines counts for the register above it too. Two functions that show neither rule's witness apart show neither read as one. But a function that holds a `FIPR` and no load, read with a compiled one below it, shows `fipr-shared`'s witness at the lower function's `FIPR`, in place of `fipr-unloaded`'s at its own.
- In a function with C beside inline text, the count takes in what the C part loads, so the `FIPR`s of a `#pragma inline_asm` body can make `fipr-shared`'s witness with the C's loads.
- A routine that the [inter-module optimizer](#input-provenance) made holds a block of a compiled function and none of its other lines.

### fipr-unloaded

A `FIPR FV4,FV0` is a `fipr-unloaded` witness at its line where at least one of FR0 to FR7 has no [load](#fiprs-loads) anywhere in its function. The witness names each such register. For `o.src`:

<!-- example products: input o.src -->
```
_dot:
          FMOV.S      @R4+,FR0
          FLDI0       FR3
          FMOV.S      @R4+,FR1
          FMOV.S      @R4+,FR2
          FMOV.S      @R5+,FR4
          FMOV.S      @R5+,FR5
          FMOV.S      @R5+,FR6
          FIPR        FV4,FV0
          RTS
          FMOV.S      FR3,FR0
_late:
          FMOV.S      FR15,@-R15
          ADD         #-8,R15
          FIPR        FV4,FV0
          FMOV.S      FR3,FR0
          FADD        FR15,FR0
          FMOV.S      FR4,FR15
          FDIV        FR5,FR15
          MOV         R5,R2
          MOV.L       R4,@R15
          MOV.L       R5,@(4,R15)
          MOV.L       @R15,R3
          FMOV.S      @R2+,FR4
          FMOV.S      @R3+,FR0
          FMOV.S      @R3+,FR1
          FMOV.S      @R3+,FR2
          FMOV.S      @R3+,FR3
          FDIV        FR5,FR15
          FMOV.S      @R2+,FR5
          FMOV.S      @R2+,FR6
          FMOV.S      @R2+,FR7
          ADD         #8,R15
          RTS
          FMOV.S      @R15+,FR15
```

<!-- example products: run -->
```sh
build/shckit inspect --entry _dot --end _late o.src
build/shckit inspect --entry _late o.src
```

<!-- example products: output -->
```
o.src:9: _dot: operand: fipr-unloaded (FR3 FR7)
o.src:12: _late: none
```

`_dot` loads FR0 to FR2 and FR4 to FR6, fills FR3 by `FLDI0` and reads FR7 as its caller left it. `_late` loads all eight below its `FIPR` on line 15, which reads them as the entry left them, so it shows nothing.

What shows nothing: a register that the function loads anywhere, above the `FIPR` or below, and that the `FIPR` reads as the entry left it, as in `_late`, or as something else filled it. SHC's scheduler writes both from C. A function that takes a vector in FR4 to FR7 and never loads them shows the witness because their loads are none, not because they hold an argument. No rule reads which registers a function reads as its caller left them, or counts an `FTRV`'s loads.

### fipr-shared

A function holds a `fipr-shared` witness where it holds more `FIPR FV4,FV0` than [loads](#fiprs-loads) of one of FR0 to FR7, and at least one load of it. The count is per register: a register with no load is `fipr-unloaded`'s, at every `FIPR`, and this rule doesn't name it.

**The reported lines.** The witness is the function's count, and the lines inspect names are a convention. For a register with c ≥ 1 loads, skip the function's first c `FIPR FV4,FV0` in the order of the text. Each one after them is a witness that names the register, reached or not, whichever of them the function runs first. Where the loads stand doesn't choose the lines: two `FIPR`s with one load of each register below both still make the second a witness. For `p.src`:

<!-- example shares: input p.src -->
```
_blend:
          FMOV.S      @R6+,FR4
          FMOV.S      @R6+,FR5
          FMOV.S      @R6+,FR6
          FMOV.S      @R6+,FR7
          FMOV.S      @R4+,FR0
          FMOV.S      @R4+,FR1
          FMOV.S      @R4+,FR2
          FMOV.S      @R4+,FR3
          FIPR        FV4,FV0
          FMOV.S      FR3,FR8
          FMOV.S      @R5+,FR0
          FMOV.S      @R5+,FR1
          FMOV.S      @R5+,FR2
          FMOV.S      @R5+,FR3
          FIPR        FV4,FV0
          FADD        FR3,FR8
          RTS
          FMOV.S      FR8,FR0
_twice:
          MOV         R5,R2
          MOV         R4,R3
          FMOV.S      @R3+,FR0
          MOV         R4,R1
          FMOV.S      @R2+,FR4
          MOV         R5,R0
          FMOV.S      @R3+,FR1
          FMOV.S      @R2+,FR5
          FMOV.S      @R3+,FR2
          FMOV.S      @R2+,FR6
          FMOV.S      @R3+,FR3
          FMOV.S      @R2+,FR7
          FIPR        FV4,FV0
          FMOV.S      @R0+,FR4
          FMOV.S      @R1+,FR0
          FMOV.S      @R0+,FR5
          FMOV.S      @R1+,FR1
          FMOV.S      @R0+,FR6
          FMOV.S      @R1+,FR2
          FMOV.S      FR3,FR8
          FMOV.S      @R1+,FR3
          FMOV.S      @R0+,FR7
          FIPR        FV4,FV0
          FADD        FR3,FR8
          RTS
          FMOV.S      FR8,FR0
```

<!-- example shares: run -->
```sh
build/shckit inspect --entry _blend --end _twice p.src
build/shckit inspect --entry _twice p.src
```

<!-- example shares: output -->
```
p.src:16: _blend: operand: fipr-shared (FR4 FR5 FR6 FR7)
p.src:20: _twice: none
```

`_blend` loads each of FR4 to FR7 once and keeps them across two `FIPR`s, so the `FIPR` below the first, on line 16, is the witness. `_twice` loads each register twice, once for each `FIPR`. As many loads of a register as `FIPR`s show nothing, wherever they stand, and neither do more.

### Constants

**A constant** is a number in decimal, `H'`, `B'`, `Q'` or `D'`, with an optional sign, or a symbol whose definition is an `.EQU` or `.ASSIGN` of such a number. It is read as asmsh reads it, a 32-bit word: `H'FFFFFFFF` and `-1` are both −1, and `-H'FFFFFFFF` is 1. An expression is no constant. A symbol `.ASSIGN` defines takes the value of the `.ASSIGN` [it names](#names) at its use, and 0 above the first.

`small-constant` and `integer-constant` read `MOV.L #x,Rn`, which asmsh expands into a pool load, and a PC-relative `MOV.L label,Rn` or `MOV.L label+n,Rn`, n in decimal, of the `.DATA.L` item n bytes past the label's definition, counted through the `.DATA` and `.RES` lines below it. Where `MOV.L #x,Rn` stands above x's first `.ASSIGN`, asmsh gives `#x` the value x has where it writes the pool, not 0. inspect doesn't place the pool, so it doesn't take `#x` as a constant there.

A pool word they can't read is the limit **pool-word**:

- one loaded through an expression other than label or label+n, through a label with no definition, or at a displacement from PC;
- one inside an item or a pad, or in a `.DATA.W` or `.DATA.B` item;
- one in or past a data line with a continuation, or past any line but `.DATA`, `.RES`, a label, a blank and a comment, such as `.ALIGN`, `.DATAB`, `.SDATA` or `.FDATA.S`.

So is a word in a run of data the text names, where the word is from −128 to −1 or its use makes `integer-constant`'s witness. The run is the data lines around the word and the lines before and among them other than an instruction, a `.SECTION` and an `.END`. The text names the run where a line names a label in it, up to its last data line, other than as the source of a PC-relative `MOV.W` or `MOV.L`: an `.EXPORT`, `MOVA`, a `.DATA` item or `#label` can name it. Such a word may be a variable, and inspect, which computes no addresses, judges that by names alone.

**Pool words written from bytes.** A pool word SHC writes as a symbol, or as a difference of symbols, is no constant, and once linked it can hold any number. A text that writes such a word as its number is outside both rules' evidence, and SHC's own code can then show `integer-constant`'s witness ([evidence](inspect-evidence.md#integer-constant)).

**small-constant.** A `MOV.L` of a constant from −128 to −1 is a `small-constant` witness at its line, naming the constant. A word in a run of data the text names is the limit `pool-word` in place of the witness. The words from 0 to 32767 and from −32768 to −129 are [`integer-constant`](#integer-constant)'s.

### integer-constant

Where `MOV #imm` or `MOV.W` could load the word, SHC is known to use `MOV.L` only for a float's bits, for `LDS`. So `integer-constant` reads what the word is used for.

**The load.** A load as [Constants](#constants) gives it, of a constant from 0 to 32767 or from −32768 to −129. The words from −128 to −1 are `small-constant`'s, whatever their use.

**The paths.** From the load the rule follows the paths the [stack rule](#the-stack-rule) follows, and past calls, knowing at each line which registers hold the word. A copy, `MOV Rm,Rn`, carries the word to Rn, and a write of a register takes it away.

**The first use.** Apart from a copy, the first line on a path that reads a register holding the word settles the path:

- as the witness where it reads the word as an integer: by `ADD`, `SUB`, `AND`, `OR`, `XOR`, `NOT` or `NEG`, a shift or a rotate, `CMP/xx`, `TST` or `DT`, `EXTS` or `EXTU`, `MUL`, `MULS`, `MULU`, `DMULS`, `DMULU`, `DIV0S` or `DIV1`, or as the address or the index of any instruction, a load, a store, `JMP` and `JSR` among them;
- as none where it reads it any other way: by an `LDS` or `LDC` of a system register, `LDS Rn,FPUL` among them, as the data of a store or a push, or by `ADDC`, `ADDV`, `SUBC`, `SUBV`, `NEGC`, `XTRCT`, `SWAP`, `BRAF` or `BSRF`.

**Calls and exits.** Where control leaves a line, past its slot:

- a `JSR`, `BSR` or `JMP` with the word unread in R4 to R7 settles the path as the witness;
- any other call, `JSR`, `BSR` or `BSRF`, takes R0 to R7, and the path goes on with the word in R8 to R15;
- a return, `RTS` or `RTE`, a `TRAPA`, a `BRAF`, any other `JMP` and a branch out settle the path as none.

A write that leaves no register holding the word settles the path as none too. So does an `LDC` to SR, or an `RTE` ahead of its slot, with the word in R0 to R7: either can switch the bank those names mean, and the SH-4 runs an `RTE`'s slot with SR already restored.

**Joins.** Where paths join, a register holds the word only where it does on each of them: a read of one that holds it on some alone settles the path as none, and so does a join that leaves no register holding it on all. The rule follows a loop until each line's facts settle. A path that keeps the word unread and never leaves the function, as an endless loop can, settles nothing.

**The result.** The load is a witness, naming its constant, where a path settles as the witness and no path settles as none or meets a [limit](#limits). Where a path meets a limit and no path settles as none, the limit is the inspection's. A word whose run of data the text names is the limit `pool-word` in place of the witness. For `w.src`:

<!-- example integers: input w.src -->
```
_clear:
          MOV         #0,R0
          MOV.L       #H'00000080,R7
?loop:
          MOV.L       R0,@R1
          DT          R7
          BF/S        ?loop
          ADD         #4,R1
          RTS
          NOP
_store:
          MOV.L       L1,R1
          LDS         R1,FPUL
          FSTS        FPUL,FR3
          RTS
          FMOV.S      FR3,@R4
L1:
          .DATA.L     H'00000080
```

<!-- example integers: run -->
```sh
build/shckit inspect --entry _clear --end _store w.src
build/shckit inspect --entry _store w.src
```

<!-- example integers: output -->
```
w.src:3: _clear: operand: integer-constant (#128)
w.src:11: _store: none
```

`DT` reads `_clear`'s count first on every path. In `_store`, `LDS` reads the same word first, so it shows nothing.

### zero-displacement

A `MOV.B`, `MOV.W` or `MOV.L` through an `@(d,Rn)` whose d is the [constant](#constants) 0 is a `zero-displacement` witness at its line. asmsh assembles `@(0,Rn)` as the displacement form with 0, not as `@Rn`. `@(0,GBR)`, which the GBR builtins write, is no register displacement, and the rule doesn't read it.

### fschg-slot

An `FSCHG` in the delay slot of `RTS`, `RTE`, `BRA`, `BRAF`, `JMP`, `BSR`, `BSRF`, `JSR`, `BT/S` or `BF/S` is an `fschg-slot` witness at its line. The rule reads where the `FSCHG` stands, and keeps no count.

The slot is the first line below the branch that control doesn't pass, so [lines control passes](#the-function) may stand between the two, a label among them. The branch is one of the function's lines. The rule follows no path: it reads each `FSCHG` of the function, reached or not. Its kind is `operand`, the nearest of the three: SHC writes the instruction, and the witness is where it stands. For `u.src`:

<!-- example slots: input u.src -->
```
_copy:
          FSCHG
          FMOV        @R5+,DR0
          FMOV        DR0,@R4
          RTS
          FSCHG
_store:
          ADD         #64,R4
          FSCHG
          FMOV        XD14,@-R4
          FMOV        XD0,@-R4
          FSCHG
          RTS
          NOP
```

<!-- example slots: run -->
```sh
build/shckit inspect --entry _copy --end _store u.src
build/shckit inspect --entry _store u.src
```

<!-- example slots: output -->
```
u.src:6: _copy: operand: fschg-slot
u.src:7: _store: none
```

`_copy` writes its second `FSCHG` in the slot of its `RTS`, on line 6. `_store` writes it above the `RTS`, on line 12, and leaves the slot a `NOP`.

The rule places no slot past an `.ALIGN`, a `.SECTION` or another line that is no instruction and that control doesn't pass, and where the stack rule reaches such a branch it meets the limit `delay-slot`. asmsh can still assemble the `FSCHG` into the slot, past an `.ALIGN` that writes no fill, a `.POOL` with no literal waiting or a `.SECTION` that resumes the branch's section, and the rule doesn't read it there.

In a text drop-inline-align has patched, an `FSCHG` that SHC compiled from C can stand in the slot of a branch from inline text. The rule reports the `FSCHG`'s line; it is the branch that came from inline text.

### After FSCHG

`fschg-pairs`, `fschg-dt`, `fschg-stores` and `fschg-register-moves` each find their witness at a line where the count of `FSCHG`s is odd on every path [the stack rule](#the-stack-rule) follows to it:

- The count starts at 0 at the entry, whatever `--sz` gives, and counts an `FSCHG` in a slot too.
- Past a join of paths that disagree on whether it is odd, or a write to FPSCR, it is unknown, and an unknown count is no witness.
- A [limit](#limits) hides the witness: past a call, a jump or an `.ALIGN` the rule knows no count.

Three of the rules read an `FMOV` by its code word's register field. A single register and a pair with the same field encode the same word, which with SZ 1 moves the pair, so the rules read the spellings alike.

In a text drop-inline-align has patched, an `FSCHG` from inline text can make the count odd at a later line SHC compiled from C, and that line is a witness. It is the `FSCHG`, not the reported line, that no template wrote. In the text as R10 writes it, the `.ALIGN 4` below the inline text stops the count.

#### fschg-pairs

An `FMOV` between memory and FR8, FR10, FR12, FR14 or DR8 to DR14, whose register field is 8, 10, 12 or 14: `FMOV.S FR12`, `FMOV FR12` and `FMOV DR12` are one word. The memory operand is any of `@Rn`, `@Rn+`, `@-Rn` and `@(R0,Rn)`, through any register, R15 among them. XD8 to XD14, fields 9, 11, 13 and 15, are outside the rule, and so are moves between registers, which are `fschg-register-moves`'.

#### fschg-dt

A `DT`, whatever its register. For `t.src`:

<!-- example counts: input t.src -->
```
_copy:
          FSCHG
?loop:
          FMOV        @R5+,DR0
          DT          R6
          FMOV        DR0,@R4
          BF/S        ?loop
          ADD         #8,R4
          FSCHG
          RTS
          NOP
_store:
L527:
          MOV         R4,R3
          ADD         #64,R3
          FSCHG
          FMOV        XD14,@-R3
          FMOV        XD0,@-R3
          FSCHG
          DT          R5
          BF/S        L527
          ADD         #64,R4
          RTS
          NOP
```

<!-- example counts: run -->
```sh
build/shckit inspect --entry _copy --end _store t.src
build/shckit inspect --entry _store t.src
```

<!-- example counts: output -->
```
t.src:5: _copy: operand: fschg-dt
t.src:12: _store: none
```

`_copy` counts its loop down on line 5, between the `FSCHG`s on lines 2 and 9. `_store`'s `DT` on line 20 stands below the `FSCHG` that closes each pass's run. The rule reads the `DT` alone, not the loop: a compare, a conditional branch, a label and an `ADD` at an odd count show nothing.

#### fschg-stores

An `FMOV` to memory from FR4, FR6, DR4 or DR6, whose register field is 4 or 6: `FMOV.S FR4,@-R1`, `FMOV FR4,@-R1` and `FMOV DR4,@-R1` are one word. The memory operand is any of `@Rn`, `@-Rn` and `@(R0,Rn)`, through any register, R15 among them. A load into those registers is no witness, nor is a store of DR0, DR2 or an XD pair. XD4 and XD6 have fields 5 and 7, as FR5 and FR7 have.

#### fschg-register-moves

An `FMOV` between two FPU registers: FRm and FRn, or a DR or an XD register on each side, as asmsh takes them, with a size or without. `FMOV DR0,XD0`, `FMOV.S FR0,FR1` and `FMOV FR0,FR1` are one word.

### stack-written

A write to R15 is a `stack-written` witness at its line unless it is a push's or a pop's address, an `ADD` or `SUB`, `MOV R14,R15`, or the stack switch SHC writes for `#pragma interrupt(f(sp=x))`:

```
          MOV.L       R0,@-R15
          MOV.L       L1,R0
          MOV.L       R15,@-R0
          MOV         R0,R15
          ...
          MOV.L       @R15+,R15
          MOV.L       @R15+,R0
          RTE
```

The switch is exempt only with its head whole:

- its head stands above the function's first branch, call, jump or return, though other instructions may stand above it;
- between `MOV.L R0,@-R15` and `MOV.L R15,@-R0`, the head loads R0 from no other general register: first by a `MOV` of `#imm`, a label, `@(disp,PC)` or `@(disp,GBR)`, or by `STC GBR,R0`, then by any more of those, a `MOV` of `@R0`, an `ADD #imm,R0`, an `EXTU.B` or a `NOT` of R0 into itself, a `SHLL2 R0` or a `SHLL8 R0`;
- the head's `MOV R0,R15` is exempt, and in a function with such a head so is each `MOV.L @R15+,R15`, wherever it stands;
- lines control passes may stand between the head's instructions, and its `MOV`s may go without a size.

Any other write to R15 is a witness: `MOV R0,R15` after a call, `MOV.L @R15,R15`, or a load of R15 from a pool.

### fpscr-save

A push of FPSCR through R15, `STS.L FPSCR,@-R15`, or its pop, `LDS.L @R15+,FPSCR`, in a function that holds an `RTS` is an `fpscr-save` witness at its line. Either is enough alone, and it and the `RTS` may stand anywhere in the function, reached or not. R15 may be written `SP`. FPSCR's other moves, a copy of FPSCR through R15, and other registers' pushes and pops through R15, FPUL's among them, are outside the rule. For `f.src`:

<!-- example fpscr: input f.src -->
```
_g:
          STS.L       FPSCR,@-R15
          FMOV.S      @R4,FR2
          FMUL        FR2,FR2
          FMOV.S      FR2,@R4
          LDS.L       @R15+,FPSCR
          RTE
          NOP
_f:
          STS.L       FPSCR,@-R15
          FMOV.S      @R4,FR2
          FMUL        FR2,FR2
          FMOV.S      FR2,@R4
          LDS.L       @R15+,FPSCR
          RTS
          NOP
```

<!-- example fpscr: run -->
```sh
build/shckit inspect --entry _f f.src
build/shckit inspect --entry _g --end _f f.src
build/shckit inspect --entry _g f.src
```

<!-- example fpscr: output -->
```
f.src:10: _f: abi: fpscr-save
f.src:1: _g: none
f.src:2: _g: abi: fpscr-save
```

`_f` returns by `RTS`, so its push on line 10 is a witness. `_g` is the same function returning by `RTE`, and up to `_f` it shows nothing. Without `--end` its lines take in `_f`'s `RTS`, and its own push on line 2 becomes a witness.

### pr-save-below-branch

A push of PR through R15, `STS.L PR,@-R15`, is a `pr-save-below-branch` witness at its line where it stands in the run of a conditional branch above it: below a `BT` or `BF`, or below the slot of a `BT/S` or `BF/S`.

**A run** is the lines below a conditional branch, in the order of the text, reached or not, up to the first that ends it:

- a label: on a line of its own, on an instruction, the push's own among them, or on a directive, as every `.EQU` and `.ASSIGN` has one;
- `BRA`, `BRAF`, `JMP`, `RTS`, `RTE` or `TRAPA`;
- data, or a directive other than `.EXPORT` and `.IMPORT`.

Any other instruction stays in the run, a call and its slot among them, and so do blanks, comments, and `.EXPORT` and `.IMPORT` lines with no label, with their continuations. The first instruction below a `BT/S` or `BF/S` is its slot, which runs on both paths, so a push there is no witness of that branch. The branch is one of the function's lines. R15 may be written `SP`, and the push may go without its size. For `v.src`:

<!-- example saves: input v.src -->
```
_late:
          TST         R4,R4
          BT          L1
          STS.L       PR,@-R15
          JSR         @R5
          NOP
          LDS.L       @R15+,PR
L1:
          RTS
          NOP
_early:
          TST         R4,R4
          BT          L2
          RTS
          NOP
L2:
          STS.L       PR,@-R15
          JSR         @R5
          NOP
          LDS.L       @R15+,PR
          RTS
          NOP
```

<!-- example saves: run -->
```sh
build/shckit inspect --entry _late --end _early v.src
build/shckit inspect --entry _early v.src
```

<!-- example saves: output -->
```
v.src:4: _late: abi: pr-save-below-branch
v.src:5: _late: incomplete: call
v.src:11: _early: none
v.src:18: _early: incomplete: call
```

In `_late`, the push on line 4 is a witness of the `BT` on line 3, and the call on line 5 is a limit beside it. In `_early`, the `RTS` and the label `L2` end the `BT`'s run above the push, so `_early` shows no witness, and its call on line 18 is still a limit.

**Labels.** SHC starts every function at a label, a static one at an `Lnn` label like any branch target, and it can write a static function right below a branch of the function above, with no return between them. So the rule reads a branch and a push together only where no label stands between them, and needs no `--end` to keep one function's branch from another's push. It reads that a line holds a label, never the label's name. Without `--end` the function's lines take in each function below the entry in its block, and a witness there is reported under the entry's name. In a text written from bytes the writer supplies the labels. There the witness shows that the branch and the push aren't one C function's, and not that no C function starts between them: with the label SHC writes there, the same bytes show none. The inter-module optimizer is another matter: it writes the push, so in a module it rewrote the branch and the push can be one C function's all the same.

A push below `BRA`, a call, a jump or a return with no conditional branch above it in its run is outside the rule. So are PR saved another way, by `STS PR,Rn`, by a copy's `MOV.L` or through another register, and PR's pop, `LDS.L @R15+,PR`.

### return-above-entry and return-below-entry

| rule | R15 after the slot of | witness |
|---|---|---|
| `return-above-entry` | an `RTS` or an `RTE` | above its value at the entry |
| `return-below-entry` | an `RTS` | below its value at the entry |

Each witness stands at the slot's line and names R15's offset after it. The stack rule reports it on any path it follows, even one that never runs. R15 above the entry before a return's slot shows nothing, and R15 below it before an `RTS`'s slot is a frame. A branch out shows neither, and nor does R15 below the entry after an `RTE`'s slot.

That C can't make either witness on a path the rule follows rests on the frame argument, which is unfinished and was read for R10 alone. For the other releases the evidence is compiles and, for R32, its scheduler, and 6.0 AD compiled nothing. No compile of C found so far makes either witness ([the frame argument](inspect-evidence.md#the-frame-argument)). For `b.src`, whose epilogue leaves out a pop:

<!-- example below: input b.src -->
```
_f:
          MOV.L       R14,@-R15
          STS.L       PR,@-R15
          ADD         #-8,R15
          ADD         #8,R15
          RTS
          LDS.L       @R15+,PR
```

<!-- example below: run -->
```sh
build/shckit inspect --entry _f b.src
```

<!-- example below: output -->
```
b.src:7: _f: abi: return-below-entry (SP -4)
```

## The stack rule

The stack rule follows control from the entry. `return-above-entry`, `return-below-entry` and the four rules [after FSCHG](#after-fschg) use what it knows at the lines it reaches. `integer-constant` follows its paths too, but from each load, and it goes on past a call where the stack rule stops.

The rule follows control through `BRA`, `BT`, `BF`, `BT/S` and `BF/S` to labels in the function, through each delay slot, and to the function's returns, `RTS` and `RTE`. It computes no addresses, solves no branch, and assumes nothing of a call: a call, a jump and the rest are [limits](#limits).

**A branch out**, as a tail call's `BRA` is, goes to a label in its `.SECTION` block, outside the function's lines, that marks an instruction outside them too, past lines control passes. The rule ends the path at the branch, past its slot where it has one, and a conditional branch's other path goes on. Ending it is no limit: the rule takes it that control comes back to the function's lines from a branch out only through the entry, as it takes the function's bounds on trust.

**What it knows:** R15's offset from its value at the entry, R14's if R14 holds one, FPSCR.SZ, and whether the `FSCHG`s run since the entry are odd or even in number. Each line changes them so:

| line | what it changes |
|---|---|
| an `ADD` of a signed byte, in any radix | adds to the offset |
| a push or pop through R15 or R14, a `MAC` operand among them | moves the offset by its width: 1, 2 or 4 bytes by the size asmsh takes, `.L` for a `MOV` and `.W` for a `MAC` written without one; 4 for `LDS`, `LDC`, `STS` and `STC`; 4 or 8 for an `FMOV` by SZ, whatever its size |
| `FSCHG` | flips SZ and the count |
| a write to FPSCR, by `LDS` or `LDS.L` | makes SZ and the count unknown |
| a copy of R15 to R14, or back | gives the destination the source's offset |
| any other write to R15 or R14 | loses its offset |
| an expansion, `MOV.W`, `MOV.L` or `MOVA` of `#x` | writes its register alone, wherever asmsh puts the literal |

SZ 1 with FPSCR.PR 1 is undefined on the SH-4, and inspect reads an `FMOV`'s width from SZ alone.

A path that joins another keeps the facts both agree on, and a loop runs until each line's facts settle. A line that leaves R15's offset unknown, and a join of paths that disagree on it, is the limit **stack-unknown**. The walk continues, but cannot show a stack witness until it knows R15's offset again; a later copy from R14 can restore it.

`return-above-entry` and `return-below-entry` rest on SZ as the rule knows it, with `--sz` or without: a write to FPSCR between a function's FR saves and their restores can change the restores' width, and the rule makes SZ unknown there.

### Without --sz

`--sz 0` or `--sz 1` gives FPSCR.SZ at the entry, which sets the width of an `FMOV` through memory. Without it, the rule runs under SZ 0 and under SZ 1, since the entry's SZ is one of them. `return-above-entry` or `return-below-entry` stands only where both runs find it, naming the offset nearer the entry: under either SZ, R15 is at least that far from it. One that a run finds alone is the limit `stack-unknown` at its line, and a limit either run meets is the inspection's. `fipr-unloaded` and `fipr-shared` don't run twice. They read a missing `--sz` as `--sz 0`: under either, a load counts as written except in a function that holds an `FSCHG` or a write of FPSCR ([FIPR's loads](#fiprs-loads)). For `z.src`:

<!-- example sz: input z.src -->
```
_f:
          FMOV.S      @R15+,FR4
          ADD         #-8,R15
          RTS
          ADD         #4,R15
```

<!-- example sz: run -->
```sh
build/shckit inspect --entry _f --sz 0 --all z.src
build/shckit inspect --entry _f --sz 1 --all z.src
build/shckit inspect --entry _f --all z.src
```

<!-- example sz: output -->
```
z.src:1: _f: none
z.src:5: _f: abi: return-above-entry (SP +4)
z.src:1: _f: none
z.src:5: _f: incomplete: stack-unknown
```

The pop on line 2 moves R15 4 bytes with SZ 0 and 8 with SZ 1. The slot on line 5 brings R15 back to the entry with SZ 0 and leaves it 4 bytes above with SZ 1, so with `--sz 1` line 5 is a witness, and without `--sz` it is the limit `stack-unknown`.

## Limits

| limit | where inspect meets it |
|---|---|
| `call` | `BSR`, `BSRF` or `JSR` |
| `opaque-transfer` | `JMP`, `BRAF`, `TRAPA` or `SLEEP` |
| `branch-target` | a branch to a label in its `.SECTION` block, outside the function's lines, that marks no instruction outside them; or a branch whose target, as the branch reads it, is no label asmsh defines, such as one with an offset or `$` |
| `section-change` | a `.SECTION` line, or a branch across one |
| `entered-delay-slot` | a slot reached other than from its branch |
| `delay-slot` | a delayed branch whose slot shckit can't place, as when an `.ALIGN` or a `.SECTION` comes next, or whose slot lies past the function's last line |
| `data-flow` | data |
| `assembler-layout` | `.ALIGN`, `.POOL`, `.NOPOOL` or another directive that writes no data |
| `continued` | an instruction with a continuation below it |
| `fallthrough` | control past the function's last line, or into `.END` |
| `stack-unknown` | a line or a join that leaves R15's offset unknown. Without `--sz`, a line or a join that does so under either SZ, and the line of a witness the stack rule finds under one SZ alone |
| `pool-word` | a `MOV.L` of a pool word inspect can't read; or of a word in a run of data the text names, where the word is from −128 to −1 or its use makes `integer-constant`'s witness |
| `instruction-effect` | an instruction whose effect the stack rule or `integer-constant` doesn't know; both know the effect of every instruction in the [opcode table](opcodes.md) |

Every limit names a line. `continued` and `pool-word` are limits wherever the line stands in the function; any other is one only where control reaches its line. `call`, `opaque-transfer` and `stack-unknown` are no limits of `integer-constant`. It meets any other where a path from a load it follows reaches that limit's line. It follows calls and `SLEEP`, and a `JMP`, `BRAF` or `TRAPA` settles its path.

## Evidence

[inspect-evidence.md](inspect-evidence.md) holds each rule's evidence, linked from the rule's row in [the rules](#the-rules), and the record of what was compiled and read. A **reading** examines SHC's own stages. In a **compile**, a release compiles C and inspect reads what it wrote. Neither the compiles nor Hitachi's tools are in the repository.
