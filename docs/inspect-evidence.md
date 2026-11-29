# inspect's evidence

Each rule of [inspect](inspect.md#the-rules) claims that no SHC compiler of the Dreamcast family is known to write its witness from C. Below is the evidence for each claim, in the rules' order, then what has no rule and why, and last the record of the compiles and readings the evidence rests on.

## Scope

A counterexample is C that a release of the family compiles to a rule's witness, under `-code=machinecode` or `-code=asmcode`, outside inline text. It refutes the rule, which is then dropped, or narrowed to what stays true. Where the reading shows what such C would take in the compiler, the rule's evidence says so. If you find such C, please send it in a pull request, with the release and the options it was compiled under: we want to grow these rules with the Dreamcast decompilation community.

"Outside inline text" is about what the witness rests on, not about who wrote its line. A line SHC compiled from C can be a witness that stands on inline text around it: R10's own `DT` between two inline `FSCHG`s is one ([fschg-dt](#fschg-dt)).

Each claim is about a whole function as SHC wrote it. Lines that hold part of a function, and a module the inter-module optimizer rewrote, are outside every claim ([input provenance](inspect.md#input-provenance)). The optimizer [makes three rules' witnesses from C](#the-inter-module-optimizer).

A **reading** is of SHC's stages: its front end, shcfrt, its other stages shc and shcmdl, and its back end's stages, SHCGEN, SHCPEP and SHCASM, which turn a function's records into instructions and write them as an object or as text. A **compile** is C put through a release, with inspect reading what it wrote. A reading of one release says nothing by itself of another, and a 6.0 AD stage that is 5.1 R13's file byte for byte is no compile of 6.0 AD. A compile shows what a release writes for the C tried, and nothing of other C. Each rule says what was read for it, and [release coverage](#release-coverage) gives the whole matrix.

Every reading assumes that allocation succeeds, and most also that initializers are framed as written:

- **Allocation.** Every allocation the compiler makes succeeds. When one fails, SHCPEP writes out the records it holds, one it is part way through copying among them, and a compile's exit status doesn't show that none failed. Whether such a compile can still end in an object wasn't settled.
- **Framing.** A rule that rests on the records SHC's stages write also rests on SHCGEN framing each initializer as shcfrt wrote it, since SHCASM would read a misframed one's data as records. The probes found no misframed initializer, but no reading shows that none can be, and a C source that a misframing turns into a witness refutes the rule it breaks. `dmuls`, `dmulu`, `movca`, `cache-line` and `zero-displacement` don't depend on it: they rest on SHCASM's encoder alone.

The compiles are recorded investigations, not a corpus in the repository. The C and text quoted here can be checked on the page, but the counts can't be rerun from the checkout. They come from check and inspect, from scripts over the texts and the binaries, and from readings, as each says ([populations](#populations)).

A SYSROF object can't settle a function's origin in place of its code. It names its writer, `C_SH` for SHC's direct object and `A_SH` for asmsh, but asmsh writes `A_SH` for SHC's own assembly output too: 565 of the 590 members of the Katana SDK 1.20J's `ninja.lib` carry it, every member the patches rebuild from C among them.

## Opcode rules

In R10 and R32, SHCASM encodes every instruction from its form rows, ORing a row's operand fields into its base word, so a row's fields only add bits to it. In those two, one function of SHCASM writes an instruction's word or its text, printing the mnemonic of the form row the word would come from, and SHCASM's other text is directives, operands, names, comments and the inline text it copies. Under `-code=machinecode`, every 5.x release refuses `#pragma inline_asm` with error 2808 and `#pragma asm` with 2708.

The opcode rules rest on one of two arguments. Either no form row can make the word, or a row can and no stage is known to write its op.

### rotcl, rotcr and swap

No release writes `ROTCL`, `ROTCR`, `SWAP.B` or `SWAP.W` for C.

In each release, SHCASM's encoder forms ROTCL's word only for internal op 0x4f, ROTCR's only for 0x5f, and SWAP.B's and SWAP.W's only for 0x46. No other form row can make the four words. No stage writes the three ops: not SHCGEN's record writers, template rows or kind mapping, not SHCPEP's node writer, byte constants or shift table, and not SHCASM's builders. Beyond their form rows, only SHCASM's and SHCPEP's tables of op names spell ROTCL, ROTCR and SWAP, only debug dumps read those tables, and no other stage holds the names. No front end has a rotate or swap builtin: byte swaps compile to shifts, masks and ORs, or to byte moves through memory, and a bit shifted from one word into the next to `ROTL` or `ROTR` and `AND #1`.

**Read.** Under `-code=machinecode` the reading covers every 5.x release. Under `-code=asmcode` it covers 5.0 R10 and R32, whose text writer was read; for the others' text it is inference. No `-code=asmcode` text of [the sweeps](#the-sweeps) holds any of the four.

### dmuls and dmulu

No release writes `DMULS.L` or `DMULU.L` for C.

No release's encoder has a form for either word: R10's form table has 199 rows and each other release's 182, and none names DMULS.L or DMULU.L or can make its word. No stage of any release holds the text DMUL, so the two stand as instructions in `-code=asmcode` text only as inline text. That is the argument, read in every 5.x release. Beside it, every front end refuses `long long` with error 2102, and none has a builtin for a 64-bit product: products compile to `MUL.L` or call `__muli`, and divisions call the runtime.

### movca and cache-line

No release writes `MOVCA.L`, `OCBI`, `OCBP` or `OCBWB` for C.

None of R10's 199 rows or R32's 182 can form the word of `MOVCA.L R0,@Rn`, `0000nnnn11000011`, or of `OCBI`, `OCBP` or `OCBWB @Rn`, `0000nnnn10010011`, `10100011` and `10110011`, even with each field taken to set any twelve bits at its shift. No stage of any release from R10 to 5.1 R13, shc, shcfrt, shcmdl, SHCGEN, SHCPEP or SHCASM, holds the text MOVCA or OCB, so the four stand as instructions in `-code=asmcode` text only as inline text. The prefetch builtin's record maps to PREF, whose register operand selects no other cache operation.

**Read.** Two encoders, R10's and R32's, and the text of every release from R10 to 5.1 R13. For the other releases' encoders it is inference from that text and the compiles. No compiled function of the sweeps holds any of the four.

### sett

No release writes `SETT` for C.

In R10 and R32, SHCASM forms SETT's word, H'0018, only from SETT's form row, which it reaches only for internal op 0x8f. The one other row whose base word has no bit outside H'0018 is CLRT's, H'0008, which has no fields, as SETT's has none. Here the row exists and would encode: SHCGEN's op table marks 0x8f valid, and SHCASM's reader would encode a record of it. So the rule rests on there being no writer. No stage of either release writes op 0x8f: not SHCGEN's record writers, its record constructor, its template rows or its kind mapping, not SHCPEP's node writer or any other store of a record's op, and not SHCASM's record builders or the records it fills a delay slot with. The text SETT is in no stage but SETT's row and the tables that name records in a debugging dump, so `SETT` stands as an instruction in asmcode text only as inline text. C that computes with T compiles to other instructions: a signed `(x+y+1)/2` to `MOV #0,R3`, `CMP/GT R0,R3`, `ADDC R3,R0` and `SHAR R0`, `(a+b+1)>>1` to `ADD`, `ADD #1` and a shift, and `_builtin_tas` and `_builtin_gbr_tst_byte` to `TAS.B` or `TST.B` and `MOVT`.

**Read.** R10 and R32. In R10 each store that could write a record's op was read; in R32 a scan sorted some of SHCPEP's and SHCASM's. For the others it is inference from the compiles. None of the 5,462 texts in the sweeps' directories holds `SETT`, against 151 that hold `ADDC`. In their 1,408 listings the word H'0018 stands in code only twice, each a `.DATA.W` entry of a switch table and no instruction.

### cmp-str

No release writes `CMP/STR` for C. The rule reads no operand and no line around the instruction, so it has no narrower form to fall back on.

The argument runs in four steps, over the twelve releases from R10 to 5.1 R13.

**Only op 0x57 makes the word, as far as the field functions were read.** In each of the twelve, form row 51 forms `CMP/STR`'s word, `0010nnnnmmmm1100`, from base word H'200C with a register field at bit 4 and one at bit 8, and SHCASM reaches that row only for internal op 0x57. Eight other rows have a base word with no bit outside H'2FFC, and each lacks a bit of H'200C that its fields can't add. Seven lack bit 2 or bit 3 and have no field below bit 4: `MOV.B Rm,@Rn`, `MOV.B Rm,@-Rn`, `MOV.B Rm,@(R0,Rn)`, `TST Rm,Rn`, `CLRT`, `CLRMAC` and `SETT`. The eighth, `MOV.B @(R0,Rm),Rn`, lacks bit 13, and R10 forms its memory field from the register byte, sign-extended and shifted to bit 4 (`0x403f67`), so the field's bits from 12 up are all clear or all set. The other releases' field functions weren't read.

**No stage is known to write op 0x57.**

- *SHCGEN.* In each of the twelve, SHCGEN builds its records in one fixed buffer, and every mention of the buffer in the image is a push of its address before a call. Nine functions receive it, the record writer, seven fillers and one that reads a record, and from them the pointer reaches 19 or 20 functions through no indirect call. Through it eight instructions write a record's first byte, its op: each filler's store of its second argument, and a store of zero that discards a record (R10 `0x427e5c`). The writer builds two more records on its own stack, a `BRA` and a label, to step over a pool. So a `CMP/STR` record from SHCGEN would need a filler called with op 0x57. In R10 each argument is an immediate, none of them 0x57, or one of three things:
  - a choice between immediates, such as `EXTS` or `EXTU`, `AND` or `TST`, a conditional branch or its opposite, a shift left or right, and one of three labels by its node's kind;
  - a template row's own op word. Of the 6,319 rows of R10's 538 named templates and 155 unnamed ones, none has an op word whose low byte is 0x57;
  - the result of the kind mapping (`0x41c8e0`): an immediate, one of those choices, or on an error path the mapping's own argument, whose low byte is zero. For C's orderings it returns 0x51 to 0x56, `CMP/HS`, `CMP/GE`, `CMP/HI`, `CMP/GT`, `CMP/PZ` and `CMP/PL`, and `CMP/EQ`, 0x50, is an immediate. Those seven are the compares C reaches. `CMP/STR` is the eighth in the encoder, and no path to it from a tree node was found.

  In the other eleven a script found the fillers' calls by their shape. No immediate there is 0x57, and the arguments that aren't immediates were read only in 5.1 R13, in part.
- *SHCPEP and SHCASM.* R10's SHCPEP builds a node at 13 calls of its node writer (`0x40b5f0`), each with an immediate op. It rewrites an op in place to an immediate, or to one of six shift ops from a table, and every byte immediate it stores is one of 35 values, none 0x57. Otherwise it copies: its reader stores the op that SHCGEN's stream holds (`0x40db82`). R10's SHCASM builds a record at 143 calls of its node writer (`0x4106a0`), where the op is one of 32 immediates, a select of two, or the op of another record, which it copies for a slot or an exit. The byte stores that arithmetic feeds, 53 in each of the two stages, write a byte of a record or an operand past its first, an operand's kind, a flag, a character of text, a size or a length, and none a record's op. In each of the other eleven a script found the two node writers by their shape, and no immediate op at their calls is 0x57.
- *Constants.* A search of the 36 stage files found no immediate or data byte that writes op 0x57. Of the 2,277,517 instructions a walk of control reaches in them, those with a byte 0x57 in an immediate or a displacement are compares that read an op, the bound of a switch over ops and the end of the range 0x50 to 0x57 of the ops that set T; a message number, `push 0x1357`; the C runtime's digit conversion, `add bl,0x57`; and the address of its number buffer, `[esp+0x257]`. Each data byte 0x57 is text, a table of the C runtime, the import table, a byte of an address, SHCASM's form row 87, `SHLL`'s, for op 0x4a, or an operand word of a template row. No select of two constants, which the stages' own compiler wrote with `sbb` or `setcc`, makes a low byte of 0x57 at any step a script follows. It follows none past a `lea`, which one or two selects of SHCASM reach in nine of the releases: each adds the select to an address, of a stack buffer or of the text SHCASM is writing.

**A record of it would be encoded and printed.** In R10, each stage's table of record formats gives op 0x57 the format of the other compares, SHCGEN's record writer writes any op its table doesn't mark zero, and SHCPEP's reader stores whatever op its input holds. So the rule rests on there being no writer, as [sett](#sett) does. In each of the twelve, only `shcasm.exe` and `shcpep.exe` hold the text CMP/STR: SHCASM's form row, and SHCPEP's table of op names for a dump of its node list. In R10 and R32, whose text writer prints the mnemonic of the form row a record's word would come from, `CMP/STR` stands as an instruction in `-code=asmcode` text only for op 0x57 or within inline text; for the others that is inference. Under `-extra=p=80` SHCPEP prints its node list, and under `-extra=p=2000` at each pass, naming ops 0x50 to 0x57 `CMP/EQ` to `CMP/STR`, so a record of op 0x57 it held at any pass would be printed. 1,865 compiles printed 421,688,550 names, 2,971,181 of them compares, and none is `CMP/STR`.

**The string runtime holds `CMP/STR`, and C calls it.** SHC's `<string.h>`, as the Katana SDK 1.20J has it, defines `strcmp` and `strcpy` as `_builtin_strcmp` and `_builtin_strcpy`, and declares `memcmp`, `strlen`, `strncmp`, `strchr` and `memchr` as plain functions. In each of the twelve, SHCGEN's table of builtins gives `strcmp` code 0, and SHCGEN pushes the numbers of two runtime routines, `_quick_strcmp1` and `_slow_strcmp1`, where R10's call generator compares a callee's name with `_builtin_strcmp` (`0x405a2b`, `0x405b4f`, `0x405b5f`). Under `-cpu=sh4 -optimize=1 -speed`, R10 and 5.1 R13 compile `int c_ll(void) { return strcmp("abcdefg", "abcdefh"); }` to `STS.L PR,@-R15`, three `MOV.L`s of the literals and of `__quick_strcmp1`, `JSR @R3`, `NOP`, `LDS.L @R15+,PR` and `RTS`. `strcpy` is pairs of `MOV.B` for a short literal, and otherwise a call of `__slow_strcpy` or `__quick_strcpy`. Of the other builtins only `tas` and `gbr_tst_byte` test a byte, by `TAS.B` and `TST.B`. `CMP/STR Rm,Rn` sets T when a byte of Rn equals the byte of Rm in the same place, so against a register of zero it finds a zero byte in a word. The runtime ends a string a word at a time that way: in the SDK's `sh4nlfzz.lib`, `__quick_strcmp1` and `_quick_strcpy1` hold four `CMP/STR` each.

**Read.** R10 line by line, and the other eleven by script, at the tables, immediates, data bytes, template rows, builder calls and buffer path above. 6.0 AD's `shcgen.exe`, `shcpep.exe` and `shcasm.exe` are 5.1 R13's files, and of its front end only the builtin names were read.

**Compiled.** C written to reach the instruction went through each release from R10 to 5.1 R13, in both modes: the string builtins on each kind of operand, zero-byte and byte-equal tests by masks, shifts, casts, unions and bitfields, string routines by hand in the runtime's shape, the compares one `OR` or one increment away from 0x57, and data of bytes 0x57, which a misframed record would read as its op. The options were the family compiles' probes', 38 sets beyond them, `-cpu=7000` and `-cpu=7600`, and each single bit of `-extra`'s keys `a`, `b`, `c`, `g`, `m`, `p`, `r` and `t`, the bits under `-code=machinecode` in R10 and part of R26 alone. Of 25,289 compiles, 22,050 wrote a text or a listing that holds code, 1,167,731 functions in all, and none holds `CMP/STR`. A control, `CMP/STR R0,R4` in a `#pragma inline_asm` body, is copied into the text under `-code=asmcode` by R10, R32 and 5.1 R13, and refused under `-code=machinecode` with error 2808.

**Inspected.** inspect read each code section whole, as one function, in 26,807 distinct texts of 538,840 functions: the 8,030 retained texts on disk, the family compiles' probes, this rule's probes and refutation, other rules' texts, and 82 `#pragma inline_asm` bodies cut from the sources of the decompilation shckit grew out of. The witness shows in one, the control. check refuses 14 more of the other rules' texts, none of which holds the text CMP/STR. The 22,476 listings among the texts hold 16,999,666 instruction words, none of `CMP/STR`'s form, and 80 `.DATA.W` words that have it. In the refutation's texts, 63 lines hold the name inside the string of an `.SDATA`. The texts of [the sweeps](#the-sweeps) weren't read for this rule: they weren't found as a population of their own.

**Open.**

- The heap stores. SHCPEP's and SHCASM's records live on the heap, and their stores were read by value: R10's one by one, each store's source found by a walk back along the listing, and the other releases' by script. Of those releases' 3,869 byte writes at offset 0 of a pointer, 295 store arithmetic that can give 0x57, and 204 couldn't be sorted. A store through a pointer nobody typed could be a record's.
- SHCGEN's record pointer was followed, in each of the twelve, by a script that reads registers in address order, not along every path.
- Each stage reads its records from a file the stage before wrote, and SHCASM reads back a stream of its own. That framing wasn't read.
- Outside R10, the op arguments that aren't immediates were read only in part, in 5.1 R13, and the encoder's field functions not at all.
- Two or more bits of `-extra` together, a bit of `frt`, a compile whose allocation fails, and 6.0 AD's front end, which names one builtin 5.1 R13's doesn't, `trace`.

A writer in the compilers would be a store of 0x57, or of a value that can be 0x57, into a record's first byte: an op argument of 0x57, a template row whose op word is 0x0057, or arithmetic on an op, as `op + 1` on `CMP/PL`'s or the assignment of a 4-bit field through a pointer to a record. In the encoder, another row whose base word and fields together can form `0010nnnnmmmm1100` would break the argument: for `MOV.B @(R0,Rm),Rn`, a field function that sets bit 13 with the other fixed bits matching. C that makes SHC write the instruction would refute the rule.

**A string that holds the text.** `_text` is what 5.1 R13 writes under `-cpu=sh4 -fpu=single -optimize=1 -speed` for `const char *q4(void) { return "x\n          CMP/STR     R4,R5\n"; }`, cut down to its own pool word, with its string set below it from SHC's section of constants. SHC parts a string at each line end, so a line of assembly in one stays the operand of an `.SDATA`, which the rule doesn't read. `_zero` is a witness, for contrast:

<!-- example strings: input q.src -->
```
_zero:
          MOV         #0,R0
          CMP/STR     R0,R4
          RTS
          MOVT        R0
_text:
          MOV.L       L248+2,R0  ; L239
          RTS
          NOP
L248:
          .RES.W      1
          .DATA.L     L239
L239:
          .SDATA      "x"
          .DATA.B     H'0A
          .SDATA      "          CMP/STR     R4,R5"
          .DATA.B     H'0A,H'00
```

<!-- example strings: run -->
```sh
build/shckit inspect --entry _zero --end _text q.src
build/shckit inspect --entry _text q.src
```

<!-- example strings: output -->
```
q.src:3: _zero: opcode: cmp-str
q.src:6: _text: none
```

## Operand rules

### fipr-registers, ftrv-registers and fsca-registers

No release writes `FIPR`, `FTRV` or `FSCA` for C with operands other than `FV4,FV0`, `XMTRX,FV0` and `FPUL,DR0`.

R10 writes FIPR, FTRV and FSCA, and R32 FIPR and FTRV, only for builtins, each from a template that fixes its operands. The FIPR template fixes `FV4,FV0`, and the scalar dispatcher has no FIPR exit. Each of the 15 FTRV template rows fixes `XMTRX,FV0`. The FSCA template fixes `FPUL` and `DR0`: with two results live at once, R10 writes `DR0` twice and stores the first between, never `DR2`. A `#pragma global_register` for an FR register doesn't move these operands. In R32, SHCASM forms FIPR's word only for internal op 0xd6 and FTRV's only for 0xd8, and takes the vector fields from the record's operands unchecked. Only SHCGEN's template rows write the two ops, and its register map takes FV and XMTRX to themselves. SHCPEP changes operands only in records of other ops, renames only integer registers, and copies a record whole. SHCASM changes no record's registers, and SHCGEN's data stream, which reaches SHCASM past SHCPEP, holds only data directives. R32 writes the two for `_builtin_fipr`, `_builtin_ftrv`, `_builtin_ftrvadd`, `_builtin_ftrvsub`, `_builtin_mtrx4mul`, `_builtin_mtrx4muladd` and `_builtin_mtrx4mulsub`, and refuses each under `-fpu=double` with error 2804, so the FIPR and FTRV rules hold under every `-fpu`.

**Read.** R10 and R32 for FIPR and FTRV, and R10 alone for FSCA: R32's reading doesn't extend to FSCA. For the other releases it is inference from the compiles. R32 compiled three files of builtin calls in both modes under an SDK's options and sixteen variations of them, and wrote 752 FIPRs and 640 FTRVs, each `FV4,FV0` or `XMTRX,FV0`. In [the family compiles](#the-family-compiles) every release from R10 to 5.1 R13 writes these builtins' FIPR as `FV4,FV0`, FTRV as `XMTRX,FV0` and FSCA as `FPUL,DR0`, with the same pointer passed twice, with results live together, and with two FSCA results live at once.

### fipr-unloaded and fipr-shared

No release compiles C to a function that holds `FIPR FV4,FV0` and leaves at least one of FR0 to FR7 without a load (`fipr-unloaded`). Nor does one compile C to a function with fewer loads of any one of those registers than `FIPR FV4,FV0` (`fipr-shared`).

Both rules need the same two facts: the template loads each of the eight registers, and no pass takes such a load away. `fipr-shared` needs a third: no pass leaves more `FIPR`s than loads, by copying a `FIPR` onto another path or by merging two templates' loads but not their `FIPR`s.

**One template writes the op.** In each of the twelve releases, one row of SHCGEN's named templates holds `FIPR`'s op, 0xd6: in R10's `ainlin033` (`0x43f7d0`), and in the others' `ainlin030`. Each `shcgen.exe` holds the word `d6 00 00 00` once in its data, in that row, and no instruction with the immediate 0xd6, and `shcpep.exe` and `shcasm.exe` only compare with it. A scan of every byte 0xd6 whose twelve-byte grid leads to a terminator row, in a named template or not, finds that row alone. The scan found no second template row that writes `FIPR`.

**It loads the vector.** R10's template is two set-up rows, `FSCHG`, four rows that load DR4, DR6, DR0 and DR2 through an operand's register with post-increment, the `FIPR FV4,FV0` row and `FSCHG`. From R26 on it is two set-up rows, eight rows that load FR4 to FR7 and FR0 to FR3 the same way, a command row and the `FIPR` row, the same bytes in all eleven releases but one command number. R10's interpreter (`0x4112e0`) walks a template twelve bytes a row up to its terminator, and skips a row only on the conditions in the row's third and fourth bytes (`0x411324`, `0x412714`), which are zero in every row of this template. `_builtin_fipr` is builtin code 35, which names this one descriptor. The later releases' rows have the same zero bytes, and their interpreters weren't read.

**No pass takes a template's load.** SHCPEP gives each operand a kind: 1 is a register, 2 is `@Rn`, 8 to 12 are the other memory operands, and 3 and 4 are the two that change their register, `@Rn+` and `@-Rn` (`0x4088c0`, `0x408998` to `0x4089e1`). Its operand compare (`0x409d80`) never matches a kind 3 or 4: it leaves at once for either, and answers equal only for two null operands (`0x409dc1` to `0x409dd0`). Four passes delete a load or a store, or make a load a register move, and none can take a load through `@Rn+`:

- `delload` (`0x40c210`) deletes a load to a register when a later move to that register comes before any use. Its candidate must have a source of a kind other than 3 and 4 (`0x40c2aa` to `0x40c2b6`). `FIPR` is also on R10's list of ops whose destination is read as well as written (`0x405ec0`, `0x41050a`). In all twelve releases SHCPEP's mask table gives FV0 the bits of FR0 to FR3 and FV4 those of FR4 to FR7, so each template load has a use at the `FIPR`.
- `delmemld` (`0x40c540`) takes a first load whose source is of kind 2 or 8 to 12 (`0x40c5db` to `0x40c5fb`), and a second whose source the compare matches (`0x40c7d3`).
- `delstld` (`0x40c970`) takes a store to a destination of a kind other than 3 and 4 (`0x40ca24` to `0x40ca33`), and a later load whose source the compare matches (`0x40cbf8`).
- `delstore` (`0x40cdc0`) skips kinds 3 and 4 (`0x40ce3b`).

R10 has a second guard: its pair loads are eight-byte nodes, and each of the four passes stops its scan at one (`0x40c306`, `0x40c675`, `0x40caad`, `0x40ceb6`). The later releases load four-byte singles and have no such stop. Each of the twelve keeps the passes' tests and the compare's: 5.1 R13's compare (`0x40bf90`, `0x40bfd3` to `0x40bfdf`) and its `delload` (`0x4137f9` to `0x413954`) were read, and the head and scan of one more pass; the others are matched by shape. In R10's SHCPEP four more functions test for an `FMOV` and change nodes, and none takes a template's load:

- one folds an `ADD` into the address of a load through `@Rn` or `@(0,Rn)` (`0x4114f0`), which a template's load isn't;
- one makes a second load of one constant a register move (`0x4117f0`), and its scan stops at a `FIPR`;
- one gives a load the destination of a register move of what it loaded, and deletes the move (`0x411d70`): a template register's first use is the `FIPR`, which is no move;
- one makes `@Rn+` and `@-Rn` out of an `ADD` beside a load or a store through `@Rn` (`0x4129b0`): it makes kinds 3 and 4, and doesn't take them.

R32 has the same four by their compares, which weren't read, and two more that make a push and a pop out of frame moves.

**Nothing copies a `FIPR` without its loads.** This is what `fipr-shared` adds, and it is the argument's weakest step. In R10, `d_comcd` (`0x413b20`) merges code that two blocks share. Its compare, `dc_cmp` (`0x4141a0`), takes each block's last node (`0x414eb0`), needs the first block to end in a jump (`0x4141f1` to `0x4141fa`) and the second to end in one too or to fall through (`0x414236` to `0x414267`), and walks both blocks backward. So a merged stretch is a common tail. A template's `FIPR` stands below its loads, so a tail that takes a load takes the `FIPR` too.

In R10 the walks that choose a node for a slot give none at a `FIPR`: the slot pass's (`0x416c0c`, `0x416c9a`, `0x41a04e`) and those of the pass over conditional branches (`0x417cba`, `0x417dbd`, `0x4180c3`). From R26 on a `FIPR` does go into a slot. The routine that puts a node in a conditional branch's slot copies the branch to a new slot, copies the chosen node over the branch's old slot and deletes the node where it stood: in R10 (`0x417f1b`, `0x417f25`, `0x417f2e`), in R26 (`0x41756b`, `0x417575`, `0x41757e`) and in 5.1 R13 (`0x41124f`, `0x411256`, `0x41125c`). That is a move, which leaves the count as it was. The pass over conditional branches reaches a slot only through it, and is its one caller in each of the three (R10 `0x417e59`, R26 `0x4174b3`, 5.1 R13 `0x41119b`). R26's pass (`0x417080`) keeps five of R10's tests of a node's op, for 0x11, 0x23, 0x95, 0x93 and 0x99 (`0x417401` to `0x417421`), and no longer has the tests that follow them in R10's, of an eight-byte node and of ten ops, `FIPR`'s among them (R10 `0x417c9b` to `0x417cf4`). It still tests the label record's count against 1 as R10's does (`0x41725b`, `0x4172de`, `0x41735a`), and still ends in that routine. 5.1 R13's compares the same five ops as R26's (`0x4110f3` to `0x411113`).

Running `FIPR FV4,FV0` twice on one path can change the result, since it reads FR3 and writes it. A copy on another path, below a branch that parts a template's loads from its `FIPR`, could raise the function's count without running twice. The pass over conditional branches moves a join's first node up into a slot, and merging takes nodes away: neither puts a branch there. That is inference, and no compile shows such a copy.

What that step leaves unread, from R26 on:

- the node copier's other callers. In each of R10, R26 and 5.1 R13, SHCPEP's node copier (`0x414a20` in R10) is called 27 times from nine functions: the routine above, three that their strings name, and five that no string names. In R10 three of them test for a `FIPR` among ten ops, and in R26 and R13 those three don't. What they copy wasn't read;
- what fills the slot of a branch that isn't conditional. 59,950 of the second round's `FIPR`s stand in the slot of `BRA`, `JSR`, `RTS`, `JMP`, `BSRF` or `BRAF`. R10's slot pass gives none at a `FIPR` and doesn't call the routine above, and from R26 on SHCPEP compares an op with `FIPR`'s at two places only (R26 `0x4055c5`, `0x40fe54`; 5.1 R13 `0x40e178`, `0x418617`). Whether those releases move a node into such a slot or copy it wasn't read: that no copy stands in one rests on the compiles;
- the pass over conditional branches and its slot routine, line by line, in every release. R26, R27 and R28 put a `FIPR` in the slot of an `RTS` where no other release does, so those three treat the node more freely than R10's reading shows;
- R10's common-code pass beyond its compare, and every other release's.

**The count is the function's.** SHCASM's scheduler knows the loads feed the `FIPR`: a dump of its dependence list, by 5.1 R11 or R13, names the eight loads as the `FIPR`'s parents. From R26 on it [gives up at cycle 200](#the-schedulers-give-up) all the same and puts what it hasn't issued at the top of its window, which can leave a `FIPR` above its own loads. A window ends at each label, branch and return and holds 32 instructions at most ([pr-save-below-branch](#pr-save-below-branch)), and a function starts at a label. So the give-up reorders the instructions of one function, and a count over the function doesn't see it. That is why the rules count over the function and follow no path. `_late` in [inspect](inspect.md#fipr-unloaded) is what 5.1 R13 writes under `-cpu=sh4 -optimize=1 -speed -fpu=single` for `float q_before16(float *a, float *b, float x, float y)`, which divides `x` by `y` sixteen times and returns `_builtin_fipr(a, b) + x`, cut down to two of its divisions: the `FIPR` reads eight registers as the entry left them.

**Read.** R10: SHCGEN's templates and their interpreter, and in SHCPEP the four passes, their compare, each other function that tests for an `FMOV`, the common-code pass's compare and each walk that chooses a node for a slot. Each release from R26 to 5.1 R13: the template's rows, and the four passes' tests, found by the passes' debug strings and matched by shape. R26 and 5.1 R13: the slot routine and the pass over conditional branches at the places above, and by script which functions call the node copier and which of them test for a `FIPR`. 6.0 AD's `shcgen.exe`, `shcpep.exe`, `shcasm.exe` and `shcmdl.exe` are 5.1 R13's files, and its `shcfrt.exe` wasn't read. No release's `shcfrt` or `shcmdl` was read for these rules: what they do with a call of `_builtin_fipr` before SHCGEN sees it rests on the compiles.

**Compiled.** In [the FIPR compiles](#the-fipr-compiles) no compiled function shows either witness. What they show of the template:

- A store right above the load stays a store and a load. `float p_one(float *p, float *b, float x) { p[0] = x; return _builtin_fipr(p, b); }` under R26 is `FMOV.S FR4,@R4`, then `FMOV.S @R4+,FR0`. Four stores through `*--p` and the builtin on `p`, under 5.1 R13, are four `FMOV.S FRn,@-R1` and then `FMOV.S @R1+,FR0` to FR3: a push and a pop through one register, both kept.
- A vector built in registers goes through the frame. Two differences and a zero, as the arrays of `_builtin_fipr(u, v)`, are stored to a 32-byte frame and loaded back, in every release, and so are float arguments and a struct. After `FTRV` the result is stored and loaded again: for `float t_loc(float *a) { float v[4]; _builtin_ftrv(a, v); return _builtin_fipr(v, v); }` 5.1 R13 stores FR3 to FR0 through `@-R3` and at once loads FR0 to FR7 through `@R2+` and `@R1+`.
- A vector that several products share is loaded for each. Three products with one vector of weights load the weights three times, and repeating the call loads all eight registers twice: `_twice` in [inspect](inspect.md#fipr-shared) is what 5.0 R26 writes under `-cpu=sh4 -optimize=1 -speed` for `float s_twice(float *a, float *b) { return _builtin_fipr(a, b) + _builtin_fipr(a, b); }`.
- A result C drops keeps its loads and its `FIPR`, and a call C can't reach loses both. A literal pool can part a template, with a `BRA` and a label before the `FIPR`, and its loads stay in the function. R10 writes its template alike under each single bit of `-extra=a` from 1 to 8000 but 8, `a=80` and `a=40` among them.
- Two arms that open with the same call keep two templates whole, in every release: arms share a tail and never a head. Two that end alike keep each arm's loads and share one `FIPR` under a label. In the second round's texts of R10, R26, R32 and 5.1 R13, 32,447 labels stand right before a `FIPR`: a `BRA` names 32,437 of them, no branch names the other 10, and no conditional branch names one. For `void r_two(float *a, float *b, int k) { if (k) { _builtin_fipr(a, b); return; } _builtin_fipr(b, a); }`, 5.0 R26 under `-cpu=sh4 -optimize=1 -speed -fpu=single` ends:

  ```
            FMOV.S      @R5+,FR3
            FMOV.S      @R4+,FR7
  L354:
            FIPR        FV4,FV0
            RTS
            NOP
  ```

  Read from `L354`, those lines show `fipr-unloaded`'s witness: a part of a function, outside the claim.
- For each of FR0 to FR7, the loads through `@Rm+` alone are at least as many as the function's `FIPR`s: in the probes' 90,260 functions with a `FIPR`, and in the 68,123 of the second round's `-code=asmcode` texts. That bounds the loads' count, and doesn't trace each template load. In 33,863 of those 68,123, some register has exactly as many loads as the function has `FIPR`s, where one copy would show.
- Each release from R26 on puts a `FIPR` in the slot of `BT/S`, `BF/S`, `BRA`, `JSR` and `BSRF`, and R26, R27 and R28 in the slot of `RTS`, `JMP` and `BRAF` too: 36,511 times after `BT/S`, 29,291 after `BF/S`, 59,106 after `BRA`, 495 after `JSR`, 201 after `RTS`, 120 after `JMP`, 22 after `BSRF` and 6 after `BRAF`, and never after `BSR`. R10 puts none in a slot. In the probes' `-code=asmcode` texts, no delayed branch has in its slot a copy of its target's first instruction.
- Under `-lang=cpp`, 5.1 R13 takes the builtin declared `extern "C"`, in an `inline` function too, and its two functions with four `FIPR`s show nothing.
- In C beside inline text, the count takes in what the C part loads. A `#pragma inline_asm` body that keeps FV4 across three `FIPR`s shows `fipr-shared`'s witness in a function whose C loads FR5, FR6 and FR7 once each, and a different compile of the C around the body can take it away.

**Open,** beside what the copy step leaves unread:

- 29 of the 36 functions of R10's SHCPEP that delete a node. They were classed by the ops they compare, integer moves, constants, `ADD`, compares, shifts and extensions, labels and jumps, and not read one by one. A deleter that takes a node without testing its op would have to take a template's load and leave its `FIPR`: none was found.
- From R26 on, every peephole beside the four passes. In R26, 35 functions delete a node and seven compare an op with `FMOV`'s, as seven of R10's 36 do; they were matched to R10's and not read.
- Any release, for a pass that takes a dead post-increment off a load. The last load through each pointer increments a register nothing reads again, and a load through `@Rn` is one the four passes can take. In the compiles, the loads through `@Rm+` alone still meet the count of `FIPR`s.
- SHCASM, for whether it deletes an instruction it was handed.
- From R26 on, the interpreter: that it runs each row of the template once rests on the rows' zero condition bytes, on R10's interpreter, and on the 248,495 `FIPR`s those releases compiled in the probes with their loads beside them.
- The scheduler's windows and a label at each function, which keep the give-up inside one function, rest on what [pr-save-below-branch](#pr-save-below-branch) rests on. The scheduler wasn't read for these rules: a scan found a compare of a counter with 200 in the SHCASM of each release from R26 on, and in none of R10's, and what it guards wasn't read again.
- `optsh.exe`, whose behaviour rests on [eleven probes](#the-inter-module-optimizer).

A refutation of `fipr-unloaded` takes a second writer of the op, a run of the template that skips a load, a pass that deletes a load through `@Rn+` or makes it a register move, a pass that takes the increment off such a load, which the four passes can then take, or a function whose text SHC parts between the loads and the `FIPR`. A release whose template fills a vector otherwise, by a register move or by `FLDI0`, refutes it too. `fipr-shared` is refuted beside those by a pass that copies a `FIPR` without its loads, as into a conditional branch's slot, or one that merges the loads of two templates and leaves both `FIPR`s, as a merge of common heads would. The two ways found from C to either witness lie outside the claim: lines that hold a part of a function, as `r_two` above, and a module [the inter-module optimizer](#the-inter-module-optimizer) rewrote.

#### The witnesses in kept assembly

Beside the inline text of [the retained compiles](#the-fipr-compiles), fifteen functions that the decompilation shckit grew out of keeps as assembly show a witness:

- Ten C functions of the Katana SDK's Ninja library, 1.00J and 1.20J, each with a `#pragma inline_asm` body expanded in it, show both rules in R10's own `-code=asmcode` text. No link stands between the compiler and that text.
- `cubic_float` of the Ninja library's 1.20J `njMotLinkSrc`, in R10's own text, shows `fipr-shared` and not `fipr-unloaded`: three `FIPR FV4,FV0` from a `#pragma inline_asm` body, and one load each of FR5, FR6 and FR7 from its C.
- Four functions of Sonic Adventure and Sonic Adventure 2, three of the first and one of the second, show `fipr-unloaded` in texts written from the images' bytes.

For those four, the bytes show the witness, but not whether a [`same_code` link](#the-inter-module-optimizer) made it. That is a question of their provenance, not of the compiler, and the evidence against such a link is stronger for some of the four than for others:

- Sonic Adventure's `IP.BIN` dates its disc 1998-12-10: before 5.1 R03, the first release here that writes a supplementary file, whose `shc.exe` was linked on 1999-02-08, and before R08's `optlnksh.exe` and `optsh.exe`, linked on 1999-06-29. That covers its three and not Sonic Adventure 2's one, whose disc is dated 2001-05-29.
- Each of the four ends in `RTS` with `FMOV.S FR3,FR0` in its slot, where each of the seven routines the optimizer made ends in `RTS` and `NOP`. That rests on seven routines, not on a reading.
- Sonic Adventure 2's function and one of Sonic Adventure's are each called twice in their `1ST_READ.BIN`, by `JSR` through a pool word, with no `STS.L PR,@-R15` right above the call and no `LDS.L @R15+,PR` right below its slot: each caller pushes PR at its own entry, 9 or 28 instructions above the call. The other two have no pool word in `1ST_READ.BIN`, and no other file was read for a call, so their case is thinner.
- That decompilation rebuilds both images' C functions from the compiler's direct objects, with no optimizer in its link, and a function the optimizer had taken a block from would not match.
- A scan of an image can't settle it: the four words of the optimizer's call stand 6 times in Sonic Adventure 2's `1ST_READ.BIN` and 5 times in Sonic Adventure's, and the two that were read are ordinary compiled functions that open with a call.

### small-constant

No release loads a constant from −128 to −1 from a literal pool by `MOV.L`, for C.

In the probes, R10's SHCASM writes every PC-relative load itself, expanding the records SHCGEN and SHCPEP hand on for a constant, a call or a jump, a frame slot or its address, a label's address, a function's address under `-pic=1`, and a float constant. Its reader can take a PC-relative operand from SHCPEP's records, but none of the probes' records holds one. SHCASM lowers four kinds of record into constant loads: an integer constant, a frame slot, a frame slot's address, and an address taken PC-relative. The first three go by the value: one from −128 to 127 that names no symbol becomes `MOV #imm,Rn`, one that fits 16 bits a `MOV.W` pool load, and only a wider one or a symbol a `MOV.L` pool load. The fourth skips the first test, so a value from −128 to 127 there would become a `MOV.W` pool load, though no probe's record reaches it with such a value. None of the four loads such a value by `MOV.L`, which is all the rule reads.

`#pragma abs16`, `-abs16` and a GBR section only move a symbol's load to `MOV.W` or `MOV #imm`. A frame slot's offset goes by value the same way once `@(disp,R15)` and `ADD #imm` can't reach the slot. A call, a jump and a function's address load a symbol, or under `-pic=1` a difference of symbols. So none of those options makes a `MOV.L` pool load of a value from −128 to 127. SHCASM writes no `.EQU` or `.ASSIGN`, so a symbol it loads is no constant in its text, and it has no form for `MOV.L #x`. It writes `-code=asmcode` text from the same expansion and encoder as the object.

The integer lowering doesn't settle floats. A float constant is the one load whose value SHCASM doesn't test: its word goes through `MOVA` and `FMOV.S`, or through `MOV.L`, `LDS` and `FSTS`, or under `-cpu=sh3` through `MOV.L` and a store. That is why the rule leaves 0 and the words above it to [integer-constant](#integer-constant), which reads their use. A word from −128 to −1 as a float is a NaN with its sign set and a mantissa of H'7FFF80 or more, and C has no literal for one. In the family compiles every release from R10 to 5.1 R13 folds `0.0f/0.0f` and its negation to H'7F800001, and R10 folds a `double` NaN to H'7FF00000. A `double` whose low word is H'FFFFFFFF or H'FFFFFF80 loads that word by `MOVA` and `FMOV.S`, or under `-cpu=sh3` by `MOV #imm,Rn`. None loads a word from −128 to −1 by `MOV.L`. Where SHC turns such a NaN into other loads wasn't found, so for floats the rule rests on the probes and the compiles.

**Read.** R10. For the others it is inference from the compiles. In the sweeps R10 loads every integer from −128 to 127 by `MOV #imm,Rn`, or compares it by `CMP/EQ #imm,R0`. Its `MOV.W` items hold 16-bit values, and its `MOV.L` items only wider values, float words outside the range and symbols.

**Pool words written as numbers.** A pool word SHC writes as a symbol, or as a difference of symbols, can hold any number once linked. A text that writes such a word as its number is outside this evidence and `integer-constant`'s, and the next section gives the case where SHC's own code then shows a witness.

### integer-constant

No release loads a constant from 0 to 32767 or from −32768 to −129 from a literal pool by `MOV.L`, for C, where each path from the load reads the word first as an integer, or leaves it unread in R4 to R7 at a `JSR`, `BSR` or `JMP`.

`w_128i` is the rule in one function. In `void w_128i(float *p, int *q, int i) { p[i] = 1.794e-43f; q[i] = 128; }` under `-fpu=single -denormalize=on`, every release from R26 to 5.1 R13 loads the float's word H'00000080 by `MOV.L`, for `LDS`, and the integer 128 by `MOV.W`. So a rule on the value alone would show SHC's own code, and this one reads the word's first use: `_store` in [inspect](inspect.md#integer-constant) is that store's shape.

The rule is mostly a census, and the census shaped it. Of reading there is only R10's expansion of constants, as [small-constant](#small-constant) gives it: of the records SHCASM lowers into constant loads, it loads none whose value fits 16 bits by `MOV.L`, and it doesn't test a float constant's value. How a float's word is loaded, and what reads it, wasn't read in any release, and no stage of R26 to 5.1 R13 was read for how a float's word is loaded.

**The census.** It read each PC-relative `MOV.L`, resolved its pool word and checked it against SHC's own `; H'...` comment, with no mismatch, and followed the loaded register to its first read on every path, through slots, branches and copies. It left inline text out. It read three populations:

- the retained compiles still on disk: 7,085 texts of 65,810 functions, of every release from R10 to 5.1 R13;
- the family compiles' probes: 7,513 texts of 77,151 functions;
- probes of its own, in 8,186 compiles: 5,643 texts of 129,804 functions. Their C uses integer constants in every position, and stores float 0.0, −0.0 and the denormal words 1, 32, 127, 128, H'7FF3 and H'7FFE through every kind of store, argument and return. They went through every release in both modes, at both optimization levels, under each `-fpu` and `-denormalize` set, `-cpu=sh1` to `sh3e`, and ten more options one at a time.

Of 635,457 loads, 2,645 load a word from −32768 to 32767, each of them in a probe and each a float's word: 0, a float 0.0 with no `-fpu`, in R31 to 5.1 R13, 1,443 times; 127, 128 and 32766, denormal floats under `-denormalize=on` with `-fpu=single` or no `-fpu`, in R26 to 5.1 R13, 1,170 times; and 32 and 32755 in 5.1 R03 alone, which the others load by `MOVA` and `FMOV.S`. `LDS Rn,FPUL`, then `FSTS FPUL,FRm`, reads each first on every path. None stands in a slot, and none is read first as an integer, stored, pushed, or left unread at a call, a jump or a return. No load of such a word by `MOV.L` appears under R10, `-fpu=double`, `-double=float` or a `-cpu` other than `sh4`, and none of a word from −32768 to −1.

Every release loads an integer by value: by `MOV #imm` from −128 to 127, and by `MOV.W` for the rest of 16 bits. 5.1 R13 loads the count of `for (i = 0; i < 128; i++)` by `MOV.W L547,R6`. Under `-extra=a=1000` the 5.1 releases build the rest of 16 bits in the register without a pool, as they build the [stack switch's](#stack-written), with no `MOV.L` of such a word. Under `-cpu=sh1`, `sh2` and `sh3`, floats travel in R4 to R7 and R0, but their words go by value too: 5.1 R13 compiles `hf(1.78e-43f)` to `MOV #127,R4` and `JMP @R2`, and so do R10, R26 and R32. Under `sh2e`, `sh3e` and `sh4`, float arguments go in FR4 to FR11 or on the stack, and R10's software doubles, and `sh3e`'s, load their words by value. inspect, run on every function of the 788 texts that hold those loads or ones in inline text, finds the witness only in inline text: 34 loads, in hand-written `#pragma inline_asm` bodies.

**The compiles that narrowed it.** The rule was narrowed around the compiles that refute a rule blind to the use. Float 0.0 with no `-fpu`, in R31 to 5.1 R13, refutes a rule on every `MOV.L` pool load of a word from 0 to 127: `p[i] = 0.0f;` compiles to `MOV.L L349,R1 ; H'00000000`, then `LDS R1,FPUL` and `FSTS FPUL,FR3`. So do denormal words under `-denormalize=on`, in R26 to 5.1 R13: `p[i] = 1.78e-43f;` gives `MOV.L L349+4,R1 ; H'0000007F`, and in 5.1 R03 `p[i+1] = 4.5e-44f;` gives H'00000020. `w_128i` refutes a rule on a `MOV.L` of any word `MOV.W` could load, and so do `p[i] = 4.5916e-41f;`, H'00007FFE, in R26 to 5.1 R13, and H'00007FF3 in 5.1 R03. Each of the 2,645 loads refutes a rule that takes `LDS Rn,FPUL` as an integer read, or ignores the read.

**Open.**

- 855 of the retained compiles, of 5.1 R04, R11 and R13 but one, are no longer on disk: the family compiles read them for words from −128 to 127, but nobody read them for words up to 32767 or for uses.
- 6.0 AD compiled nothing.
- A pool word SHC writes as a symbol, or as a difference of symbols, is no constant. Under `-pic=1`, SHC adds a function's distance to an address, `MOV.L L543+40,R14 ; _gs-L549` then `ADD R0,R14`, and a text that writes such a word as its number shows the witness for SHC's own code.

### zero-displacement

No release writes a `MOV.B`, `MOV.W` or `MOV.L` through `@(0,Rn)` for C.

In R10 and R32, SHCASM's encoder passes both operands through a checker before it picks a form. The checker rewrites `@(disp,Rn)` to `@Rn` when the displacement is 0 and names no symbol, and the form, the code word and the asmcode text all come after it. SHCGEN and SHCPEP write `@Rn` itself as `@(0,Rn)` in every probe, so the rewrite produces each `@Rn` of their records. No register displacement names a symbol: their records hold one as a register and a 16-bit number, with no field for a symbol. SHCASM builds one only for a frame slot, from a positive offset, writing `@R15` for offset 0 itself, and the text writer prints a displacement as its number. So SHC writes neither `@(0,Rn)` nor `@(sym,Rn)`, in either mode, and a symbol `.EQU` or `.ASSIGN` defines as 0 is no displacement SHC writes.

**Read.** R10 and R32. For the others it is inference from the compiles. No output of the sweeps holds `@(0,Rn)`: a member or a stack slot at offset 0 is `@Rn`. The GBR builtins write `@(0,GBR)`, which has no `@GBR` form and isn't a register displacement the rule reads.

### fschg-slot

No release writes an `FSCHG` in a delay slot for C.

R10 is the one release known to write `FSCHG` ([what R10's runs hold](#what-r10s-runs-hold)). In R10 an instruction goes in a slot only where a stage marked its record for one, by bit 0x40 of the record's second byte. SHCASM's dispatcher sets a marked record aside for the next delayed branch (`0x414bad` to `0x414bde`), and gives a branch with nothing set aside a `NOP` (`0x414c44` to `0x414c4d`). The loop that writes the records (`0x414140`) writes the one set aside after each delayed branch, and has no other source for a slot. The scheduler collects its windows through the same dispatcher, so it never sees a marked record. No stage marks an `FSCHG`:

- SHCPEP sets the bit at two places, and by no other instruction that names it. `0x41743c` marks the candidate of the slot pass, a node one test read first (`0x41a030`). The test refuses a node whose op is `FSCHG`'s, 0xef, as it refuses `FRCHG`'s, `FIPR`'s, `FTRV`'s and six more. The candidates come from a walk up from the branch (`0x416b60`), which returns none at the same ops, so each instruction between a marked node and its branch was a candidate too, and none is an `FSCHG`: a node SHCPEP marks doesn't cross one. `0x417f33`, in the pass over conditional branches, marks a copy of the node another walk returned (`0x417f60`), and that walk returns none at op 0xef (`0x4180bf`).
- SHCASM sets it at eight places, on records it builds or expands, and builds no `FSCHG`: its one instruction with 0xef as an immediate is a compare in the scheduler (`0x40907a`). The exit builder marks a record of the exit (`0x40c197`). Four builders of expansions (`0x40ce60`, `0x40e250`, `0x40e850`, `0x40ebe0`) mark the last record they build only where the record they were given was marked. The dispatcher calls them for ops 0x27, 0x28, 0x2a and 0x2c, SHCPEP's `MOV_LOC`, `MOVA_LC` and `MOVI` among them, and SHCASM's frame builders call one of them for records of their own, so they pass a mark on to the load a record expands into, and originate none. Under bit 0x40 of `-extra=a`, the expansion of a float add or subtract (`0x40eeb0`) marks the pop of one of FR0 to FR3 and the `FADD` or `FSUB` itself (`0x40f2f4`, `0x40f42e`), and the expansion of a float multiply or divide (`0x40f800`) marks one record, compiled `MOV.L @R15+,R0` (`0x40ffd8`).
- SHCGEN sets the bit by no immediate. It pushes `FSCHG`'s op at two places of its template interpreter (`0x411bf8`, `0x411c25`), and SHCPEP holds the op only in compares and masks. In the 116 `-code=asmcode` texts of the matrices at `-optimize=0`, where SHCPEP doesn't run, every slot is a `NOP` but under the values of `-extra=a=` that set bit 0x40.

**The drift.** At `-optimize=0`, with bit 0x40 of `-extra=a` set and bit 0x01 clear, a marked record can land in a later branch's slot than its own, across an `FSCHG` too. For `void b_if9(M a, M b, M c, int k) { if (k) _builtin_mtrx4muladd(a, b, c); else _builtin_mtrx4mulsub(a, b, c); }`, with `M` a `float[4][4]`, R10 under `-optimize=0 -extra=a=40` writes a run that holds the `BRA` over a literal pool, with the `FADD` of the expansion above the run in its slot:

```
          ADD         #32,R2
          FSCHG
          FMOV        DR2,@-R2
          FMOV        DR0,@-R2
          FMOV        @R1+,DR0
          BRA         L573
          FADD        FR7,FR3
L573:
          FMOV        @R1+,DR2
```

FR3 is stored before it is summed, so the text is a miscompile, in both modes. What drifts is a marked record, which at `-optimize=0` is one of the expansions': an `FADD`, an `FSUB`, or a pop of R0 or of FR0 to FR3, and never an `FSCHG`. The dispatcher tests bit 0x01 where one delayed branch follows another with only marked records between (`0x414c54` to `0x414c74`); that this path makes the drift is inference from the compiles. A probe of ten functions has 19 of its 35 expanded adds and subtracts in the slot of a `BF/S` under `-extra=a=` 40, 42, 44, 48, 140, 240 and 440 at `-optimize=0`, and each in the slot of a `BRA`, as the expansion writes it, under `-extra=a=41` there and under 40, 41 and c1 at `-optimize=1`. The [count rules](#what-r10s-runs-hold) refer to this drift.

**Read.** R10: each place in SHCPEP and SHCASM that marks a record for a slot, SHCASM's writer of slots, and each instruction of its stages that holds `FSCHG`'s op. Of each release from R26 to 5.1 R13, and of 6.0 AD, SHCASM's form rows alone: none of the 182 is `FSCHG`'s, as R10's row at `0x426fc4` is.

**Compiled.** [The FSCHG compiles](#the-fschg-compiles) show the witness only in inline text, and once below it. 29 probe functions under nine sets of options put an `FSCHG` right above a call and a tail call through a pointer, a near `BSR`, the `BRA` of an endless loop and a `goto`, and at the top of loops that begin with one. Each slot takes another instruction or a `NOP`: `void a1(M m, void (*f)(void)) { _builtin_st_ext(m); f(); }` ends `FSCHG`, `MOV.L @R15,R3`, `JMP @R3`, `ADD #4,R15`. In 40 of the random texts, of 1,080 functions and 78,906 `FSCHG`s, an `FSCHG` stands right above a `BRA` 1,225 times and right above a `JSR` 18 times, and 2,686 branches go to a label whose first instruction is an `FSCHG`. Of 10,464 slots of `BRA`, 3,403 hold an instruction other than `NOP`, and of 3,465 slots of `BT/S` and `BF/S`, all but 7. None holds an `FSCHG`. `_store` in [inspect](inspect.md#fschg-slot) is what R10 writes for `void e_st(float m[4][4]) { _builtin_st_ext(m); }`, cut down to two of its eight stores, and for `if (n) { _builtin_ld_ext(m); return; }` R10 writes `TST R5,R5`, `BT L413`, `FSCHG`: an `FSCHG` right below a branch with no slot.

**Inline text.** R10 fills the slot of each branch it writes, so an `FSCHG` it compiled could stand in a slot only below inline text that ends in a branch, and only where the code below began with one. R10 writes `.ALIGN 4` below each piece of inline text. For `void w_slot(M m, int n) { if (n) back(); _builtin_ld_ext(m); }`, with `back` a `#pragma inline_asm` function of `RTS`, R10 writes `.ALIGN 4` below the inline text and reloads `m` above the run, so the rule places no slot, and in the text drop-inline-align makes of it the slot takes the load. For `void pc_slot(M m)`, whose body is a `#pragma asm` block of `BRA PA_OUT`, `_builtin_ld_ext(m);` and a block of `PA_OUT:`, it reloads nothing: R10 under `-cpu=sh4 -optimize=1 -speed` writes `BRA PA_OUT`, `.ALIGN 4` and the run's first `FSCHG`. In the text drop-inline-align makes of it that `FSCHG` is a witness, which stands on the inline `BRA`.

**Open.** The path from the dispatcher's test of bit 1 to the drift, and SHCGEN's default path for a template row, by which a row that names `FSCHG`'s op becomes its record. In R10 a refutation would take a place that marks an `FSCHG`'s record for a slot.

### fschg-pairs, fschg-dt, fschg-stores and fschg-register-moves

#### What R10's runs hold

A run is the lines after an odd number of `FSCHG`s, which R10's templates open and close. The four rules read a count of `FSCHG`s from the entry, not SZ at run time: after `_builtin_set_fpscr(s | 0x100000)`, which sets SZ, R10 writes `*--p = gf12` as H'F4CB at a count of 0, and it moves DR12 as a pair. A write to FPSCR makes the count unknown. Each rule names something C writes and a run doesn't hold, and they share the argument that only templates write a run.

- **One writer.** R10 is the one release known to write `FSCHG`. No stage of any release from R26 to 5.1 R13 holds the text FSCHG, and in the family compiles none writes it. R32 has no form for it either: no row of its 182 is FSCHG's, as R10's row 187 is, and `_builtin_fschg()` compiles to a call to an external function of that name. Take each register field as the register's number, 0 to 15, at its shift, and each displacement or immediate field as any twelve bits at its own. Then only FSCA's row, `F0FD` with DRn's number at bit 8, could form FSCHG's word, `F3FD`, and only with an odd number there, which a DRn never has.
- **Runs.** R10's `FSCHG`s come from eleven templates alone, those of `_builtin_fipr`, `_builtin_ftrv`, `_builtin_ld_ext`, `_builtin_st_ext`, `_builtin_ftrvadd`, `_builtin_ftrvsub`, `_builtin_add4`, `_builtin_sub4`, `_builtin_mtrx4mul`, `_builtin_mtrx4muladd` and `_builtin_mtrx4mulsub`. SHCASM forms FSCHG's word from one form row, for one internal op, and only template rows write that op. Of SHCGEN's 538 named templates, twelve hold a row that writes one. Each of the eleven ends at an even count, with the option bit that parts their stores clear or set, so a run opens and closes inside one builtin. The twelfth is one bare `FSCHG`, and no C is known to reach it: the table of template names alone names its descriptor, no four bytes of any section of `shcgen.exe` hold an address inside that table, and SHCGEN gives a call a builtin's code by its name (`0x41a270` to `0x41a321`), from 47 names with no `fschg` among them. So `_builtin_fschg()` is a call, as each release from R10 to 5.1 R13 compiles it, in both modes, under every profile and option tried and inside a `#pragma inline` function.
- **Rows.** After an odd number of `FSCHG`s the eleven templates hold: a load of a fixed pair, DR0 to DR6 or XD0 to XD14, from an operand, 70 rows; a store of DR0 or DR2, 34, or of an XD pair, 8; `FIPR FV4,FV0`, 1, and `FTRV XMTRX,FV0`, 7; an `ADD` of 16 or 32 to an operand's register, 5; and the set-up of an operand, 4. With the option bit set the stores stand outside the runs. No row of any template is a `DT`, and none of these is a compare, a jump or a label.
- **The set-up.** The templates of `_builtin_ftrvadd`, `_builtin_ftrvsub`, `_builtin_add4` and `_builtin_sub4` move their second pointer into a register inside a run. The row runs one of 40 descriptors through the interpreter again (`0x4122f7` to `0x4125ef`), whose rows are loads, moves, `ADD`s and float moves, and no compare, jump, label, call or `FSCHG`. Compiled, the set-up is `MOV.L @(d,R15),Rn`, `MOV.L @(R0,Rm),Rn`, `MOV.L @Rm,Rn`, `MOV Rm,Rn`, `MOV #imm,Rn`, a `MOV.L` or `MOV.W` of a pool word, or `ADD`, and in every compile it moves integer registers alone. An operand that needs a sum, a call, a conditional or a step of a counter is computed above the run's first `FSCHG`: for `_builtin_ftrvadd(a, b[--n], c)` R10 writes `ADD #-1,R14`, the index and its load, and then the run.
- **Passes.** SHCPEP compares a node's op with `FSCHG`'s at 41 places. At 39 of them the op stands in one list of ten that a pass leaves alone, and a match goes where a node the pass may not touch goes: 19 return from their function at once, and 20 jump past the change. Six branch and common-code passes hold no such compare, `br_brchg`, `d_comcd`, `dc_cmp`, `dc_cpycd`, `sw_delete` and `d_condbr`, and they weren't read for their effect on runs. The compiles show what one of them does: it joins the tails of two arms that end in runs, so that a `BRA`, its `NOP` and a label stand in a run ([what has no rule](#what-has-no-rule)). A joined tail has the same `FSCHG`s on both arms. Where both arms enter it with the count alike, each of them opens a run on both or closes one on both, and a line below the join keeps that count. That R10's joins enter so is inference.
- **The drift.** A marked record [drifts](#fschg-slot) into a run only at `-optimize=0`, where SHCPEP doesn't run, and it is an `FADD`, an `FSUB`, or a pop of R0 or of FR0 to FR3: never a `DT`, a store of FR4 to FR7 or a register move. With optimization on, a node SHCPEP marks doesn't cross an `FSCHG`.

[The FSCHG compiles](#the-fschg-compiles) test `fschg-dt`, `fschg-stores` and `fschg-register-moves`, each of which shows its witness only in inline text, or at a line R10 compiled below inline text in a text drop-inline-align patched. `fschg-pairs` is older, and its coverage is its own.

**Open,** for all four: the six passes, which descriptor the set-up takes for which class of operand, and one command of the descriptors' rows. SHCGEN's default path for a template row, by which a row that names `FSCHG`'s op becomes its record, is open too. In shcmdl one function answers whether a name is a builtin's, and its callers weren't read. The compiles show `_builtin_fschg` as a call, but how shcfrt and shcmdl lower it wasn't read. Whether an address of the bare `FSCHG`'s descriptor is computed from another base is open too: no scan shows one. C that reaches the bare `FSCHG`'s template would open a run that no builtin closes. That breaks the premise all four rules share, and a refutation of one of them still needs a witness of it at the odd count.

#### fschg-pairs

No release writes an `FMOV` between memory and FR8, FR10, FR12, FR14 or DR8 to DR14 after an odd number of `FSCHG`s on every path from the entry, for C.

Inside the runs R10 moves only the templates' pairs, DR0 to DR6 and XD0 to XD14, and for four builtins integer registers that set a pointer up. SHCASM forms a paired `FMOV` only for an 8-byte record. SHCGEN gives an `FMOV` record that size only for a DR or XD operand, which it takes only from its table of fixed registers, as template rows and constants name them. Nothing names DR8 to DR14, and the table holds no FR8 to FR15. SHCASM saves and restores FR12 to FR15 one at a time, and FR8 and FR10 singly too, only in an interrupt function's frame. SHCPEP builds no pair, and SHCASM's scheduler keeps each instruction on its side of an `FSCHG`. The front end names FR0 to FR15 alone. `#pragma global_register` takes only FR12 to FR15, refusing FR0 to FR11 with error 2822, so a global in FR12 or FR14 stays a single register, and only the allocator puts a value in FR8 or FR10. R10 has no `-fpu` and computes `double` in software, so no C type lives in a pair.

SHCASM gives FR12 and DR12 one register field, and FR14 and DR14 another, so `FMOV.S FR12,@-R4` and `FMOV DR12,@-R4` are one word, H'F4CB. R10 writes it between runs, at an even count. FR8 and DR8 share field 8, as FR10 and DR10 share field 10, and R10 writes `FMOV.S FR8,@-R4` and `FMOV.S FR10,@-R4` between runs too, for locals it keeps in FR8 and FR10 across `_builtin_st_ext` and `_builtin_ld_ext`. That is why neither decoding the word nor counting by line suffices. For `_builtin_st_ext(m); *--p = gf12; *--p = gf14; _builtin_ld_ext(m);`, gf12 and gf14 bound to FR12 and FR14, R10 writes `FSCHG`, `FMOV.S FR12,@-R4`, `FMOV.S FR14,@-R4` and `FSCHG`: the close of one run and the open of the next. So the rule counts from the entry, not by the `FSCHG`s around a move. It counts along paths: R10 shares a run's closing `FSCHG` between a switch's cases, with a branch inside the run, and a count by line is odd at moves R10 writes at an even count. And it reads only lines it reaches, where a count holds: at `-optimize=0` R10 writes return blocks that no path reaches, which pop FR12.

**Read and swept.** R10. The FSCHG compiles came after this rule and don't cover it. R10's texts in the sweeps hold 2,628 `FSCHG`s, in 102 texts of both modes. There the rule reaches 522 moves between memory and FR12 or FR14, each at a count of 0. Of the 2,212 moves between memory and FR8 or FR10 it reaches, 1,860 are at a count of 0 and 352 past a write to FPSCR. 192 more texts R10 wrote, in both modes and under several sets of options, are of C that moves FR12 to FR15 beside the vector builtins and `_builtin_fschg`. There it reaches 3,284 moves at a count of 0, and 3 past a write to FPSCR. In 10 more, for C that keeps locals in FR4 to FR11 across the vector builtins, it reaches 20 moves of FR8 or FR10, each at a count of 0.

**Open.** The rule rests on SHCPEP renaming no pair's register. Each pass read tests for a pair and an `FSCHG` before it changes a node, but not every pass was read, nor the passes that share code between branches. Under `-extra=a=80`, R10's templates part their stores into single moves, which stand at even counts ([fschg-stores](#fschg-stores)). For `*--d = gf12` between two `#pragma inline_asm` functions of one `FSCHG`, with `gf12` a global in FR12, R10 writes its own `FMOV.S FR12,@(R0,R2)` there. In the drop-inline-align output, the move is a witness that depends on the inline `FSCHG`s.

#### fschg-dt

No release writes a `DT` after an odd number of `FSCHG`s on every path from the entry, for C.

SHCPEP stores `DT`'s op in a node at one place (`0x404273`), and no instruction of SHCGEN or SHCASM stores it in one. SHCPEP makes a `DT` of a compare, `CMP/EQ #0,Rn`, `CMP/PL Rn` or `TST Rn,Rn`, in place, and only where the node right above the compare is `ADD #-1` of the same register (`0x4040f0` to `0x404265`). Where that node is an `FSCHG` it returns (`0x40412d`). So a `DT` stands where a compare stood, and a compare is C's own, written outside a builtin's runs. Without optimization SHCPEP doesn't run, and R10 writes no `DT`: the 232 `-optimize=0` texts of the matrices, in both modes, hold none.

**Compiled,** beside [the FSCHG compiles](#the-fschg-compiles):

- 15 functions under nine sets of options give two arms the same first statements inside a run, to see whether a pass lifts a common `FSCHG` above the compare and its branch. R10 joins tails and leaves heads: each arm keeps its own `FSCHG`.
- 12 functions under seven sets nest one builtin in another's operand and put one in a loop's test. The inner builtin's runs stand above the outer one's: `_builtin_add4(a, (_builtin_ld_ext(m), b), c)` compiles to the load's run, closed, and then the add's.
- `void tog3(float *d, float *s, int n) { _builtin_fschg(); do { *d++ = *s++; } while (--n); _builtin_fschg(); }` compiles to an ordinary loop, `FMOV.S @R5+,FR3`, `DT R6`, `FMOV.S FR3,@R4` and `BF/S`, between a `JSR` and a `JMP`: it holds no `FSCHG`.
- In the 40 random texts [fschg-slot](#fschg-slot) counts, a `DT` stands right below an `FSCHG` 756 times, and a compare 1,285 times.
- `_store` in [inspect](inspect.md#fschg-dt) is what R10 writes for `void l_1(M *m, int n) { do { _builtin_st_ext(*m); m++; } while (--n); }`, with `M` a `float[4][4]`, cut down to two of its eight stores.

**Inline text.** For `void w_dt(float *d, float *s) { sz_on(); do { *d++ = *s++; } while (--gk); sz_off(); }`, with `sz_on` and `sz_off` `#pragma inline_asm` functions of one `FSCHG` and `gk` a global in R14, R10 under `-optimize=1 -speed` writes its own `DT R14` between the two inline `FSCHG`s. In its text `.ALIGN 4` stands below each of them and stops the count. In the drop-inline-align output, the `DT` is a witness that depends on the inline `FSCHG`s.

In R10 a refutation would take a compare inside a template's run, or a pass that changes the order of an `FSCHG` and a `DT` or its compare.

#### fschg-stores

No release writes an `FMOV` from FR4, FR6, DR4 or DR6 to memory after an odd number of `FSCHG`s on every path from the entry, for C.

After an odd number of `FSCHG`s, R10's templates have two kinds of store row: 34 store from DR0 or DR2 (`0x411ae7`, writer `0x427850`), and 8 from an XD pair (`0x411b5e`, writer `0x427940`). They name DR4 and DR6 only as the destinations of loads, 13 rows each: the second vector of `_builtin_fipr`, `_builtin_ftrvadd`, `_builtin_add4` and the matrix products. `_builtin_st_ext` stores XD4 and XD6, whose fields are 5 and 7. The loads of DR4 and DR6, and the stores of DR0, DR2 and the XD pairs, are what the rule leaves out. Bit 0x80 of `-extra=a` parts each of those stores into two single moves (`0x427896` to `0x427930`) and moves the templates' `FSCHG`s. Compiled under it, `_builtin_st_ext` is `FRCHG`, sixteen `FMOV.S` of FR15 down to FR0 and `FRCHG`, with no `FSCHG`, and `_builtin_ftrv` closes its run and then stores FR3 down to FR0 singly. The singles stand at even counts.

The set-up's descriptors that move a float hold a float store, which would serve an operand whose address is taken while it lives in a register. C hands the set-up none. The builtins' operands are pointers, by the prototypes the front end declares: a cast of `_builtin_add4` and a pointer to it are error 2020, a new declaration of it is 2118, a float argument is 2201, and `&y` of a `register float y` is 2101. R10 keeps a variable whose address is taken in memory from the entry: for `void s1(float *a, float x, float *c) { _builtin_add4(a, &x, c); }` it writes `FMOV.S FR4,@R3` above the first `FSCHG`, and the run holds the templates' loads alone. C's own stores stand outside the runs: `*--p = x` beside a builtin stands above or below its run, and a store in the second pointer's own expression, `_builtin_ftrvadd(a, (*d = x, b), c)`, stands above the first `FSCHG`.

**Compiled,** beside [the FSCHG compiles](#the-fschg-compiles): 19 functions at `-optimize=0` and `-optimize=1` pass `_builtin_add4`, `_builtin_sub4`, `_builtin_ftrvadd` and `_builtin_ftrvsub` the address of a float parameter in FR4, FR6 and FR8, of a local, of a struct's member, of a struct a call returns and of a `double`, and none stores a float in a run. 25 functions under six sets of options give the pointer as a `gbr_base`, `abs16`, `volatile` or `global_register` variable, as a member of a member, in a 160,000-byte frame, as a constant, a string and a function's address, and in interrupt functions; their runs hold `MOV`, `MOV.L`, `MOV.W`, `MOV #imm` and `ADD` beside the templates' rows. In the 40 random texts a store of FR4 or FR6 stands right beside an `FSCHG` 10 times, each outside the run. For `void s_2(M m, float *p, float x, float y, float z, float w) { *--p = x; *--p = y; _builtin_st_ext(m); *--p = z; *--p = w; }` R10's stores of FR4 to FR7 stand above the run and below it.

**Open.** Which descriptor the set-up takes for which class of operand, and whether SHCPEP renames a template's DR0 or DR2. The templates load DR0 and DR2 from memory and compute in them in place, so no copy from FR4 to FR7 feeds a store in a run: that is an argument from the rows, not a reading of the pass. For `void pb_store(float *d, float a, float b, float c) { *d = a; d[1] = c; }`, with a `#pragma asm` block of one `FSCHG` above the two stores and one below them, R10 under `-cpu=sh4 -optimize=1 -speed` writes its own `FMOV.S FR4,@R4` and `FMOV.S FR6,@(R0,R4)` between the two inline `FSCHG`s. In the drop-inline-align output, both stores are witnesses that depend on those inline `FSCHG`s. Between two `#pragma inline_asm` functions of one `FSCHG` no compile shows one: `float w_store(float *d, float a, float b, float c, float e)`, which stores a product of its arguments there, keeps the arguments in memory and in FR13 and FR15 across the inline text, and stores the product from FR2. In R10 a refutation would take a store row that names DR4 or DR6, a float store in a pointer's set-up, SHCPEP renaming a template's DR0 or DR2, or a marked store carried into a run as the `FADD` is.

#### fschg-register-moves

No release writes an `FMOV` between two FPU registers after an odd number of `FSCHG`s on every path from the entry, for C.

No row after an odd number of `FSCHG`s has a register on both sides: R10's templates move a pair there between a register and an operand in memory. Of the 86 rows of `FMOV`'s op in SHCGEN's 538 templates, 70 load a fixed pair from an operand, 14 move between operands, and 2 store a fixed single, FR0 or FR1, in FSCA's template. None has a fixed register on both sides. The set-up's float moves get no float from C ([fschg-stores](#fschg-stores)). The expansions' own copies, such as `FMOV.S FR4,FR1`, are unmarked and stay in place, at even counts, so the drift carries none into a run.

**Compiled.** C's own copies stand outside the runs. `float r_fl(M m, float x) { _builtin_ld_ext(m); return x; }` ends `FSCHG`, `RTS`, `FMOV.S FR4,FR0`: the copy is in the slot, at an even count. In the 40 random texts a move between registers stands right below an `FSCHG` 699 times and right above one 19 times, each outside the run.

**Open.** What [fschg-stores](#fschg-stores) leaves unread: which descriptor the set-up takes for which class of operand, and whether SHCPEP renames a template's registers. For `void w_move(void) { sz_on(); gf12 = gf14; sz_off(); }`, with `gf12` and `gf14` globals in FR12 and FR14, R10 under `-optimize=1 -speed` writes its own `FMOV.S FR14,FR12` between the two inline `FSCHG`s. In the drop-inline-align output, the copy is a witness that depends on those inline `FSCHG`s. In R10 a refutation would take a template row with a register on both sides, a float move in a pointer's set-up, or a marked move carried into a run as the `FADD` is.

## ABI rules

Under SHC's calling interface a function leaves R15 as it found it (SHC compiler manual, table 2.6). No `#pragma global_register` takes R15, and no builtin names it. That is the interface; what the compilers write, wrong code among it, is what the rules below rest on.

### The frame argument

`return-above-entry` and `return-below-entry` depend on one claim: on every path the stack rule follows, with SZ as the rule knows it, R10 brings R15 back to its entry value by the end of each return's slot. The argument for it is unfinished, and it was read for R10 alone. No release's frame builders but R10's were read, so for every other release these two rules are inference from compiles, and 6.0 AD compiled nothing. No compile of C found so far, by any release, makes either rule's witness. `stack-written` and `fpscr-save` use parts of what is established below, and not the unfinished whole.

SHCASM builds a function's entry and exit from the same frame record SHCGEN writes (`0x40ae70`, `0x40b910`), with the same saved-register masks:

- The entry pushes the general registers, FR registers, PR, MACH, MACL, FPUL and FPSCR the record names, in that order, and takes the frame by `ADD #-n,R15`, or past 128 bytes by `ADD R0,R15` after a load of −n.
- The exit frees the frame by `ADD #m,R15`, or from 128 bytes by `ADD R1,R15` after a load of m, pops the same registers in the reverse order, and ends in `RTS`, or for an interrupt function in `RTE`, or `TRAPA` under `tn=`.
- A `return` before the end writes a copy of the exit or, with two or more registers saved, PR aside, a branch to it.
- Each push and pop moves 4 bytes, but an FR register's moves the width SZ gives.
- SHCASM writes the entry and the exit alike for `-code=machinecode` and `-code=asmcode`.

The frame alone doesn't settle R15 along a path: the body, SZ and the instructions' order matter too.

Established:

- **No direct `RTS`.** SHCASM passes on any `RTS` record it reads, but SHCGEN's ordinary builders and templates write none. The ordinary emitter's opcode arguments (`0x41fca0`) exclude `0x96`, the `RTS` record. The template interpreter's body roots (`0x4112e0`) lie among 548 static roots: 538 named descriptors (`0x454930..0x455a00`), the unnamed descriptor at `0x4428e8`, and nine direct bodies selected at `0x4131e5`. None of their 2,209 distinct rows emits `0x96`, and the mapped controls (`0x41c8e0`) produce none. The matcher (`0x421b30`) and the builtin selector (`0x40fa80`) read bounded descriptor fields: operand class 0 to 3 and builtin code 0 to 47. The interpreter's skips stay within each body's operand rows and can't skip its terminator (`0x412714..0x412717`). Inline text is outside these builders.
- **One exit label.** SHCGEN puts the exit label right before the exit (`0x40a1cc`, `0x40a505`). Its symbol and label guards (`0x4196fa`, `0x428a90`) keep the label in 181 to 32767, outside the named and case-label ranges. SHCFRT's symbol-count decrements cancel fresh allocations (`0x4259b0`, `0x4259e0`). SHCMDL's recovery discards temporary labels before it restores the counters (`0x41fdd3`, `0x41fde7`) and writes the original labels (`0x401598`). Every `RETURN` names the same exit label (`0x427fe2`, `0x428400`), so SHCPEP counts its reference (`0x40df24`).
- **`ENTER` first.** With optimization on, whenever SHCGEN writes `ENTER`, it puts it right after `FLABEL` (`0x409c99`, `0x409cf6`), and SHCPEP's transformations keep that prefix up to its final writer (`0x40f3c0`). Without optimization, the driver's stage table skips SHCPEP (`shc.exe`, `0x402cef..0x402d0f`, table `0x40f6e0`).
- **The section handoff.** Given that prefix and a valid form stream (open below), SHCASM's section handoff can't carry a stack instruction past it. With optimization on, the unflagged `FLABEL` reaches the slot-state reset (`0x414b46..0x414b65`, `0x414c30`). Without it, the section itself reaches the reset: `0x4146ec` and `0x414b18..0x414b1c` bypass the stashed-section path.
- **A return's slot.** For an `RTS` built from an exit, SHCASM's choice of its own slot instruction (`0x40c148..0x40c19e`) and SHCPEP's admission of a body instruction (`0x416a70..0x416abd`) test the same frame fields and exclude each other. SHCPEP refuses a body instruction that names R15 when the exit has a frame `ADD` or a PR pop (`0x416820`, `0x417570`). Which passes bring a body instruction to that test is open below.

Open, for both rules:

- **The order.** The final order of a frame's instructions is read in part:
  - R10's scheduler, in SHCASM, keeps every write to R15 in order, inside windows that end at each label, branch and return, and has no cycle cutoff. R32's gives up at cycle 200 and moves what it hasn't issued to the top of its window ([the scheduler's give-up](#the-schedulers-give-up)).
  - SHCPEP's register masks name R15 for every instruction that touches it but `DIV1 Rm,R15`, after which the rule loses R15's offset.
  - SHCPEP moves an instruction within straight-line code, or moves a join's first instruction past code it commutes with, and it can move the instruction before a case table's jump into the slot of a branch past the table. For a `switch` on a call with a stack argument, whose body opens with a `break` before its first case, it moves the call's `ADD #4,R15` into the slot of that `break`'s `BRA`, which no path runs, and the function returns 4 bytes below its entry. Each of its paths runs the call or the table's jump first, and the rule follows neither. That is why the rules hold only on a path the stack rule follows.
  - SHCASM puts the instruction SHCPEP chose for a conditional branch's slot in that slot, provided the branch forms it sized stay in step with the ones it builds.
- **Copies of an exit.** SHCPEP folds an `ADD #n,R15` that runs right before the exit, with no label between, into the frame the exit frees: one `ADD #24,R15` frees a 16-byte frame and the last call's 8 bytes of arguments. A copy of the exit frees the folded bytes too, though its path never ran the `ADD`. In every probe with a `return` before the end, the exit keeps its label in front, so nothing folds.
- **The form stream, optimized.** SHCASM's form-stream writer (`0x407d60`) and reader (`0x407d00`) pair the local byte counts. The pool-drain argument also needs the source of SHCPEP's operand copy (`0x414e00`) to survive its allocator (`0x40df70`), which can flush and free head units before it retries. Only then do the sized and the written symbolic expressions agree.
- **The form stream, unoptimized.** SHCGEN supplies the stream and pool estimates (`0x428498`, `0x429340`), and its expression lists must be dense: the sizing writer continues past zero entries (`0x418d36..0x418d4e`), while the record writer emits only the nonzero prefix (`0x42fea6..0x42febe`). Its symbol classifier tests bit 0 first (`0x429323`), but its output keeps both low class bits (`0x408367..0x408379`), and SHCASM reads both (`0x4175ce`). SHCASM also gives reserved identifiers up to 180 class 0 (`0x4175b7`), and SHCGEN's classifier has no such guard (`0x4292f0`). Whether a `MOVI` can reach these differing classifications is unread.
- **After a case table.** That a case table always has a returned record after it, through SHCPEP's `str_chg` (`0x4150c8`).
- **Before a case-table jump.** Which R15-moving instruction the slot walk can take before a case-table jump (`0x416ba0`).
- **R15's writers.** That every body writer of R15 is one the rule tracks, or one whose offset it recovers by a later copy from R14 ([the stack rule](inspect.md#the-stack-rule)). SHCGEN's R15 sentinel (`0x40417f`) can pass through generic operand selection (`0x41affa..0x41b139`), whose local checks don't show it is only read. SHCGEN also writes a `SUB` for a struct argument and a `MOV` for a stack switch ([stack-written](#stack-written)).

### stack-written

No release writes R15 for C but as a push's or a pop's address, by `ADD`, `SUB` or `MOV R14,R15`, or in a stack switch whose head stands whole.

R10's frame builders were read ([the frame argument](#the-frame-argument)), with R15's other writers open. The rest is compiles. In the sweeps, R10 and R32 write R15 in these forms alone:

- as a push's or a pop's address: `MOV.L`, `FMOV.S`, and `STS.L` and `LDS.L` of PR, MACH, MACL, FPUL and FPSCR. Both also push R15 itself, as the result's address for a call that returns a struct and for the software double routines, R10's without `-double=float` and R32's under `-cpu=sh3`;
- by `ADD #imm,R15`, and for a frame over 127 bytes by `ADD R0,R15`, `ADD R1,R15` or `ADD R2,R15` after a `MOV.W` or `MOV.L` of its size;
- by a `SUB` of R0, R1, R2 or R3, to make room for a struct passed by value;
- by `MOV R0,R15` and `MOV.L @R15+,R15`, in the stack switch alone.

No output writes `MOV R14,R15`, and the rule lets it by all the same. `MOV R15,R14` only copies R15.

**The switch.** An exemption that left out any of these load forms would report SHC's own code. Unscheduled, every switch back is `MOV.L @R15+,R15` and `MOV.L @R15+,R0`, then `RTE` with `NOP` in its slot, or `TRAPA #n` under `tn=`. The head loads x by its form:

| x | the load |
|---|---|
| an address, or a constant beyond 16 bits | `MOV.L L,R0` |
| a 16-bit constant, or a symbol under `#pragma abs16` | `MOV.W L,R0` |
| a 16-bit constant under `-extra=a=1000`, in 5.1 R01 to R13 | `MOV #imm,R0`, then `EXTU.B R0,R0`, or `SHLL2 R0`, or `SHLL8 R0` and after it nothing, one or two `ADD #imm,R0`, or `NOT R0,R0` |
| a constant from −128 to 127 | `MOV #imm,R0` |
| a pointer variable | its address, then `MOV.L @R0,R0` |
| a `#pragma gbr_base` pointer | `MOV.L @(d,GBR),R0` |
| a `gbr_base` variable's address | `STC GBR,R0`, then `ADD #d,R0` |

Under `-extra=a=1000` the 5.1 releases build a 16-bit constant from `MOV #imm` where 5.0 R10, R26 and R32 keep `MOV.W`. 5.1 R13 compiles `#pragma interrupt(h(sp=0x100))` over `void h(void) { g = a; }` under `-cpu=sh4 -extra=a=1000` to a head of `MOV.L R0,@-R15`, `MOV #1,R0`, `SHLL8 R0`, `MOV.L R15,@-R0` and `MOV R0,R15`. For each x from −32768 to 32767 outside −128 to 127, under the same options, R13 writes one of six loads after `MOV #imm,R0`: `SHLL8` and an `ADD`, `SHLL8` alone, `EXTU.B`, `SHLL8` and two `ADD`s, `SHLL2`, or `SHLL8` and `NOT`, the last once, for H'7FFF. 5.1 R01, R03, R04, R08 and R11 write the same loads for the 7,520 values of x tried, a wider x by `MOV.L` among them. Each such head refutes an exemption that knows the other loads alone.

**The head stays whole.** SHC's scheduler moves the switch as it moves a pop ([the scheduler's give-up](#the-schedulers-give-up)). From R26 to 5.1 R13, a function with a stack switch and fourteen or more float divisions has other instructions above the head: `FDIV`s, a store, or a lifted pop, `LDS.L @R15+,FPSCR` among them. From thirty-four divisions on, `MOV.L @R15+,R15` stands among the exit's pops, after `MOV.L @R15+,R5` and `MOV.L @R15+,R0` and before `LDS.L @R15+,FPSCR`, so the pops past it read the interrupted stack. In 7,035 such functions, of every release from R10 to 5.1 R13 and from 4 to 256 divisions, the head stands whole and in order above the first branch, and one `MOV.L @R15+,R15` stands below it. 5.1 R01 stops with no message on an `sp=` that names a variable, so its functions hold a constant stack alone. The heads `-extra=a=1000` builds stay whole too: in functions of R26, R32, 5.1 R01, R03, R04, R08, R11 and R13 with 1 to 100 divisions and eight values of x, with `-extra=a=1000` and without, the rule finds no witness.

**Open.** The head staying whole and loading x by one of these forms rests on the compiles, and no reading shows it. A compile that parts its instructions, or loads x another way, refutes the exemption's shape, and with it the rule as it stands.

### fpscr-save

No release pushes or pops FPSCR through R15 for C in a function that holds an `RTS`.

The argument is narrower than the frame argument: the interrupt frame's bit, FPSCR's place in it, the kind of exit, and no direct `RTS`. R10 pushes and pops FPSCR through R15 only in the frame of a `#pragma interrupt` function, which returns by `RTE` with `NOP` in its slot, or ends in `TRAPA` under `tn=`. SHCASM builds the push as the entry's last, after the general registers, FR registers, PR, MACH, MACL and FPUL and before the frame's `ADD`, and the pop as the exit's first, after its `ADD`, each under one bit of the frame record SHCGEN writes. SHCGEN clears that bit for every function but an interrupt function, under `#pragma regsave` too, though `regsave` sets it. From the same attribute it marks the record an interrupt's, so the exit ends in `RTE`, or `TRAPA` under `tn=`. Only for any other function does it end in `RTS`, and SHCASM builds no other `RTS`; SHCGEN writes no direct `RTS` record ([the frame argument](#the-frame-argument)). SHCPEP builds FPSCR's pop only in the exit it writes for a tail call, under the same bit, and writes no `RTS`. SHCGEN's own FPSCR operand is bare, in the template rows of `_builtin_get_fpscr` and `_builtin_set_fpscr`, beside an operand that resolves only to a register: that is why the builtins compile to `STS FPSCR,Rn` and `LDS Rm,FPSCR`. SHCPEP writes no memory operand that could merge either with a `MOV.L` through R15.

**Read.** R10. R32's functions in the sweeps push and pop FPSCR through R15 only where they return by `RTE` or end in `TRAPA`, but R32 wasn't read, and neither was any other release: for them it is inference from the compiles.

**Compiled.** The frame records SHCASM reads for 257 functions of the probes bear this out: 80 have the bit, each an interrupt function's; 5, of an interrupt function that neither calls nor uses the FPU, don't; and none of the 172 others does, those under `regsave`, `noregsave` and `noregalloc` among them. An interrupt function pushes FPSCR when it uses the FPU or makes a direct call, on the new stack after a `sp=` switch, and one whose calls all go through a pointer pushes none. R10 writes the pair for `-cpu=sh4` and `sh3e`, and none for `sh1` to `sh3`. C that keeps FPSCR across a call through the builtins keeps the copy in R8, R13 or R14 or in a frame slot, passes it as a fifth argument by `STS FPSCR,R3` and `MOV.L R3,@-R15`, and stores it through `*--p` by `STS FPSCR,R3` and `MOV.L R3,@-R4`. R10 merges none of them into a push of FPSCR, under any option the sweeps name for the SH-4. In the 2,901 texts R10 wrote in the sweeps' directories, 1,045 functions push and pop FPSCR through R15: 836 return by `RTE`, 209 end in `TRAPA`, and none holds an `RTS`.

**Open.** SHCGEN's operands whose kind comes from a register, and SHCPEP's copies of operands, weren't all read, so the rule reads R15 alone.

### pr-save-below-branch

No release writes, for C, `STS.L PR,@-R15` below a `BT` or `BF`, or below the slot of a `BT/S` or `BF/S`, with no label, none of `BRA`, `BRAF`, `JMP`, `RTS`, `RTE` and `TRAPA`, and no data or directive but `.EXPORT` and `.IMPORT` between them. The [inter-module optimizer](#the-inter-module-optimizer) can link C's objects into that sequence, outside the claim.

Two questions meet in this rule. One is whether SHC can put the push there, which the entry builder and the scheduler's windows answer. The other is whether a text keeps enough to tell, which its labels answer.

**Where SHC puts the push.** In R10, one function of SHCGEN opens a function's code: it writes the `FLABEL` record, then the `ENTER` record, and nothing between them (`0x409c84` to `0x409cf6`). Its record writer gets `ENTER`'s op at that site alone, and none of its 2,757 template rows holds it. SHCASM expands `ENTER` where it reads it, in the one call of its entry builder (`0x4148c1`, `0x40ae70`). The builder builds the push of PR at one place, under one bit of the frame record (`0x40b474`), and it builds no branch: its records are `MOV`, `STS`, the FR pushes, `ADD`, `MOVI` and `STC`. No other instruction of SHCASM builds a PR operand but the exit builder's pop (`0x40bd9b`). SHCGEN's 23 `STS` template rows take one of three fixed operands, by their templates MACL, FPUL and FPSCR. SHCPEP builds no `STS`, and builds a PR operand only in the pop of an exit it writes itself (`0x40b36f`). It compares with PR's number at five more places. Two stand in one pass (`0x40b670`): in a function whose records hold none of `JSR`, `BSR`, `BSRF`, `CALL` and `TRAPA`, it sets the frame record's bit that SHCASM tests for the push, and deletes each record that is `LDS.L @R15+,PR` or `STS.L PR,@-R15` (`0x40b733` to `0x40b7a1`). SHCPEP's slot walk passes over `ENTER` as over a label (`0x416ba0`), so `ENTER` goes into no slot.

R10's SHCASM orders instructions only inside a window. Its collector (`0x408aa0`) ends a window at each label, at each `BRA`, `BT`, `BF`, `BT/S`, `BF/S`, `BSR`, `BSRF`, `BRAF`, `JMP`, `JSR`, `RTS`, `RTE`, `TRAPA` and case-table jump, at one more kind of record, and at 32 records, and a branch that ends one is its last entry. One function marks that entry as writing every resource (`0x409440`). The dependence builder makes an entry wait for the nearest entry above it that writes a resource it names, and for each entry above it that reads a resource it writes (`0x4094e0`), so the branch waits, itself or through others, for every entry of its window that names a register. The push names PR and R15. So the push stands above the function's first branch where one window holds both, and in a window above the branch's otherwise.

In 5.1 R11 the same places hold: SHCGEN's one site (`0x4224a4` to `0x422516`), the one call of the entry builder and its one push of PR (`0x410100`, `0x4107fa`), SHCPEP's one PR operand, in a pop (`0x41c1dc`), its pass that deletes PR's push and pop (`0x41c4c0`), the collector's ends and its bound of 32 (`0x41b130`), and the mark on a window's last branch (`0x41b990`). R11 has a second window driver (`0x41c5a0`), which fills the windows the scheduler's give-up reorders. It takes a branch for a window's end, leaves it out of the window and hands it on after, so the give-up puts nothing of a window below its branch. Each other release from R26 to 5.1 R13 has, by a scan of its shape, one site in SHCGEN that writes `FLABEL` and then `ENTER`, one place in SHCASM that builds a push of PR, a collector that compares a count with 32 beside the chain of branch ops, and a SHCPEP that builds no `STS`, builds a PR operand at one place, among pops, and at one place compares a record's op with `STS`'s and `LDS`'s beside PR's number. 5.1 R13's entry builder is R11's byte for byte.

**What a text keeps.** SHC starts every function at a label, and joins C functions with no return between them ([what has no rule](#what-has-no-rule)). So a function's lines, bounded by names, can hold the static function below it, whose entry pushes PR below the upper function's branches, and only where no label stands between a branch and a push does one function hold both. A scan of the retained compiles found 300 function ends with no transfer above the next function's label, none of them R10's, R26's, R27's or R28's, and 89 pushes of PR below a conditional branch and its slot with nothing but that label to end the run: 82 of R32's, 5 of 5.1 R11's and one each of 5.1 R01's and R13's. Those are what refute a rule blind to labels. `f3` and `s3` as 5.1 R11 writes them show the point whole: written without the label `L239`, the same bytes show the witness, and nothing in them holds that label. In a text written from bytes, inspect can't tell whether a function's label was lost. Before the witness counts against C, the caller has to show apart from inspect that no function starts between the branch and the push, and that no `same_code` link wrote the push. `_early` in [inspect](inspect.md#pr-save-below-branch) has the shape SHC writes for a function that branches to the static function below it. The [inter-module optimizer](#the-inter-module-optimizer) writes the witness from C too, in place of a block that stood right below a conditional branch or its slot.

**Read.** R10, and 5.1 R11 in part. In each other release from R26 to 5.1 R13 a scan found the same places by their shape, and nothing was read line by line. Of SHCPEP, what builds an `STS` or a PR operand was read, its pass that deletes PR's push and pop, and R10's slot walk: its other passes weren't read for this rule, in any release.

**Compiled.**

- *Probes.* Eight files of C written to reach the witness, 148 functions: returns before a call, a call on one path and a tail call on the other, calls through pointers, in loops and behind `&&` and `||`, a rounding function that calls `floorf` on both paths, interrupt functions with `sp=` and `tn=`, frames of 256 bytes and 16 KB, structs and varargs, `#pragma noregsave`, `regsave`, `noregalloc`, `inline` and `global_register`, 8 to 40 divisions before the first branch, and `_builtin_trapa` or `_builtin_sleep` first. Each release from R10 to 5.1 R13 compiled them under the options of [the family compiles'](#the-family-compiles) probes. In each of the 84,390 functions that push PR and hold no inline text, the push stands above the function's first branch, call, jump and return, and in no slot: R11 writes `if (a == 0) return 0; return g(a) + 1;` as `STS.L PR,@-R15`, `TST R4,R4`, `BF L246`, and R10 the entry of `if (a == 0) return g(1) + 2; return g(a);` as `TST R4,R4`, `STS.L PR,@-R15`, `BF L246`. The 255 others that push PR expand a `#pragma inline_asm` body that holds the witness, the control.
- *Refutation.* 2,437 more compiles tried to put one function's push below its own branch, and none did. Among them: 560 functions of R32 and 5.1 R11 with the push, 6 to 27 divisions and a conditional branch in one window, where from 17 divisions on the give-up shows and the branch stays last; each single bit of `-extra=a=` in R10, R26, R32 and 5.1 R01 and R13, but `a=8`, SHCASM's dump bit; 420 random functions in all twelve releases under eight sets of options; and `-case=table`, `-case=ifthen`, `-goptimize`, `-structreg=4` and `-aggressive=2` in 5.1 R11 and R13.
- *Inspected.* Each code section whole, as one function, in 24,036 texts of every release from R10 to 5.1 R13: the 8,030 retained texts on disk, the family compiles' probes, this rule's probes and refutation, other rules' texts, and 82 `#pragma inline_asm` bodies cut from the sources of the decompilation shckit grew out of. They hold 178,307 pushes of PR. The witness shows 23 times, each in inline text: 19 in hand-written `#pragma inline_asm` bodies, 7 of them among the 82, and 4 in the control. check refuses 48 more of the other rules' texts, compiled under `-debug`.
- *Libraries.* In the bytes of the Katana SDKs' libraries, none of the 27,146 pushes of PR in the 10,268 distinct `C_SH` members, which hold no inline text, stands in one straight run below a conditional branch; 3 more such members couldn't be read. A run there ends upward at the slot of an `RTS`, `RTE`, `JMP`, `BRA` or `BRAF`, at a pool word a load names, at a relocated word, at bytes no record wrote and at a name the member defines, and a second pass that ends no run at a name finds none in one either. The 142 pushes that do stand in one are in `A_SH` members of eight names. 25 of the `C_SH` pushes, and 27 in the second pass, stand in a run that a conditional branch above enters, as in R11b `sofdec.lib`'s `sfd_see`, where `_SFSEE_ExecServer` ends in `BF`, `RTS` and `NOP` and the `BF` goes to `_sfsee_ExecHeadAnaly` right below.

**Open.**

- *SHCPEP.* That no pass puts a record between `FLABEL` and `ENTER`, or moves either. For R10 that is the frame argument's "`ENTER` first", which this rule didn't read again, and no other release's SHCPEP was read for it. No compile shows a branch or an entry moved.
- *R10's stores.* Nine sites of SHCGEN's emitter pass an op from a register and weren't traced. That the scheduler's masks give the push PR and R15 was taken from its operands, and that no stage turns another record into an `STS` of PR rests on scans of immediates. What would write a record of the push for SHCPEP's pass to delete wasn't found, and the other three compares with PR's number, in two routines that return a flag (`0x408af4`, `0x408d23`, `0x40912c`), weren't read.
- *The order outside R10.* For 5.1 R11 it rests on the mark on the branch and on the second driver. R11's dependence builder, the routine that hands a window out, which of the two drivers runs when, and the three record kinds R11's dispatcher expands and R10's lacks weren't read. For the other releases nothing of the scheduler was read for this rule, and from R26 on it can put what it hasn't issued at the top of its window. In the refutation's 560 functions of R32 and 5.1 R11 with the push and a conditional branch in one window, the branch stays last.
- *The join.* Where SHC drops the `BRA` to the function below, and under what test, wasn't found. Every compile that drops it writes the lower function's label there.
- *A label at each function.* That SHC starts every function at a label rests on SHCGEN's one `FLABEL` site, read in R10 and 5.1 R11 and found by its shape in the others, and on the compiles, where each function SHC's comment marks stands at a label. How SHCASM writes an `FLABEL` into the text wasn't read.

The rule took its form from the compiles that refute a rule blind to labels, so they confirm the form rather than test it.

### return-above-entry

No release compiles C to a function whose return's slot, an `RTS`'s or an `RTE`'s, leaves R15 above its entry value on a path the stack rule follows, with SZ as the rule knows it. That rests on [the frame argument](#the-frame-argument), which is unfinished and was read for R10 alone.

R10's entry pushes and frame allocation lower R15. The exit builder uses the same saved-register masks, under `#pragma interrupt`, `noregsave` and `regsave` too. The arguments pushed for a call come off after it, by an `ADD`, or by the routine itself for R10's software double routines. The builders don't fix the order along every path through the body.

**Read and compiled.** R10's frame, unfinished, and R32's scheduler. Every other release rests on compiles alone, and 6.0 AD compiled nothing. No R10 output of the sweeps takes R15 above its entry value on a path the stack rule follows: a return above the entry pops what the caller pushed, as runtime helpers written in assembly do. No text of [the family compiles](#the-family-compiles) returns above its entry value on a path the stack rule follows, and there the stack rule read mostly leaf functions and the paths before a first call.

#### The scheduler's give-up

R15 above the entry before a return shows nothing, because from R26 to 5.1 R13 SHC compiles C to it. A pop issued before its own push disproves a rule on R15 above the entry anywhere in the body. It doesn't show a return above the entry. R32's SHCASM's SH-4 scheduler gives up at cycle 200 and puts what it hasn't issued at the top of its window, above the entry's pushes when the window opens at the entry. In double precision eight chained divisions get there: `double f(double a, double b, double c, double d) { double x = 0.0; x /= a; x /= b; x /= c; x /= d; x /= a; x /= b; x /= c; x /= d; return x; }` compiles under `-speed` and `-size` to a function that starts with the epilogue's first pop, `FMOV.S @R15+,FR14`, a word of its caller's frame; seven keep the order. In single precision, where a division takes half as long, seventeen chained divisions reach the cutoff. `shc -cpu=sh4 -fpu=single -optimize=1 -speed -code=asmcode` compiles

```c
#pragma interrupt(h)
extern float g, a;
void h(void) { float x = g; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; x /= a; g = x; }
```

to a function that pops before it pushes:

```
_h:                              ; function: h
                                 ; frame size=20
          MOV.L       @R15+,R4
          FMOV.S      @R15+,FR4
          FDIV        FR3,FR4
          FMOV.S      @R15+,FR3
```

Each release from R26 to 5.1 R13 writes these two functions so, with its pops above its pushes. Every label, branch, return and `ADD` to R15 ends a window, so the pops stay on their path, and each such function is back at its entry value by the return's slot. The rule reads that slot. Where a lifted `LDS.L @R15+,FPSCR` makes SZ unknown, as in the interrupt function, the rule loses R15's offset at the next FR pop, with `stack-unknown`. The same give-up can leave a `FIPR` above its own loads ([fipr-unloaded and fipr-shared](#fipr-unloaded-and-fipr-shared)) and other instructions above a stack switch's head ([stack-written](#stack-written)).

**Open,** beside the frame argument's open parts:

- **Tail calls.** The tail-call marker keeps its meaning through SHCMDL's later transforms. It is set on exit predecessors (`SHCMDL`, `0x40d137`), after inline expansion, but where it starts doesn't show it survives.
- **Moved pops.** The source and width of each pop SHCPEP can fold or move across a call. SHCPEP's fold uses nominal widths, not SZ (`0x412b3b`, `0x412ba3`).
- **Copies of an exit**, as the frame argument gives them.

### return-below-entry

No release compiles C to a function that returns below its entry value on a path the stack rule follows, with SZ as the rule knows it. That rests on [the frame argument](#the-frame-argument), which is unfinished and was read for R10 alone.

R10's entry and exit builders use the same saved-register masks, and the frame argument's copies of an exit apply here too. R10 uses the stack for call arguments and expression temporaries: SHCGEN can push a temporary (`0x412c77`, `0x412f39`) and restore one (`0x412aa0`) without a call. The rule follows no call. SHCASM writes the same exit for `-code=machinecode` and `-code=asmcode`. Past a call to a software double routine, which pops its own arguments, R15 would read below the entry.

**SZ.** R10 compiles `_builtin_set_fpscr` to `LDS Rn,FPSCR`, which between a function's FR saves and their restores can change the restores' width: with SZ 1 at the entry and 0 written, four restores take back 16 of the 32 bytes four saves pushed, and the function returns 16 bytes below its entry. The rule loses SZ at the write, and R15's offset at the next FR pop. Nothing else changes SZ between them: `_builtin_fschg()` compiles to a call, and R10 writes `FSCHG` only in pairs inside the expansions of its vector builtins, with no push or pop between.

**Inline text.** R10 writes `.ALIGN 4` below each piece of inline text, so in its `-code=asmcode` text the rule stops there, before the `RTS` that ends a `#pragma inline_asm` function. In a text drop-inline-align has patched, it reaches the `RTS`, and a witness there stands on inline text.

**Read and compiled.** R10's frame, unfinished. R32's scheduler moves an instruction only within a window, and every label, branch, return and `ADD` to R15 ends one, so it doesn't reach this rule, but the rest of R32's reading hasn't been done. Every other release rests on compiles alone, and 6.0 AD compiled nothing. In the 2,901 texts R10 wrote in the sweeps' directories, each of the 55,229 `RTS`s the rule reached with a known offset, under `--sz 0` and under `--sz 1`, was at the entry value. The 149 it reached with an unknown one take or free a frame of 128 bytes or more by `ADD R0,R15` or `ADD R1,R15`. No text of [the family compiles](#the-family-compiles) returns below its entry value on a path the stack rule follows.

**Open,** beside the frame argument's open parts: that the body's pushes, restores and cleanup keep their paired widths under SZ 1. How SHCGEN pairs the temporaries' pushes and restores, and at what widths under SZ 1, isn't fully read. The exit label's range and the absence of direct `RTS` records are established, but they don't settle the body's paths. A return's slot holds one instruction: the exit's own, or one SHCPEP admits only where it crosses nothing that moves R15. Which passes bring a body instruction to that test is open ([the frame argument](#the-frame-argument)).

## What has no rule

### What SHC writes

A pattern a release of the family writes from C can't be a witness: one in-scope compile rejects a family-wide rule.

| candidate | what SHC writes | example |
|---|---|---|
| `FSCHG` | R10 writes it in its vector builtins' templates, 2,628 times in the sweeps. | Where it stands, or what follows it, can still be a witness: `fschg-slot` and [the count rules](#what-r10s-runs-hold). |
| `BRA`, a label and `ADD` after an odd number of `FSCHG`s | R10 lets two arms that end in runs share the closing `FSCHG`. Where the join is far it writes `JMP`, or under `-pic=1` `BRAF`, and a literal pool it forces into straight-line code puts a `BRA` and a label in a run too. Its templates write `ADD #16,Rn` and `ADD #32,Rn` there, and for an operand's address integer loads, `MOV` and `ADD`. | For `void b_if(M m, M n, int c) { if (c) _builtin_st_ext(m); else _builtin_st_ext(n); }`, with `M` a `float[4][4]`, R10 under `-cpu=sh4 -optimize=1 -speed` ends the first arm inside its run in `BRA L593` and a `NOP`, and `L593` stands in the second arm's run. |
| a `FIPR` that reads a register no load filled before it | From R26 to 5.1 R13 the scheduler's [give-up](#the-schedulers-give-up) can leave a `FIPR FV4,FV0` above its template's loads. In the probes of the FIPR compiles, 2,558 compiled `FIPR`s read a register that a load didn't write last. Of those, 626 read every register as the entry left it, and the other 1,932 read one that something other than a load wrote. None of the 2,558 is R10's. | `_late` in [inspect](inspect.md#fipr-unloaded) reads eight registers as the entry left them. With twenty `FSQRT`s before the builtin, R26 writes `FSQRT FR4` three times and `FMOV.S FR3,FR0` right above the `FIPR`. So the FIPR rules count over the function and follow no path. |
| a word that fits 16 bits, by `MOV.L` for `LDS` | With no `-fpu`, every release from R31 to 5.1 R13 loads a float 0.0 as H'00000000 by `MOV.L`, `LDS` and `FSTS`. Under `-denormalize=on`, with `-fpu=single` or no `-fpu`, every release from R26 to 5.1 R13 loads a denormal word the same way. | `void s_idx(float *p, int i) { p[i] = 1.78e-43f; }` compiles to `MOV.L L236+2,R1`, whose pool word is H'0000007F. So `integer-constant` reads the word's use ([w_128i](#integer-constant)), and `LDS` shows nothing. |
| R15 above the entry before a return | Every release from R26 to 5.1 R13 can put a pop above the entry's pushes. | [The scheduler's give-up](#the-schedulers-give-up). |
| a pop of a word the function's first pushes wrote, with a call below | SHC computes an argument that is an expression into its register, pushes it across a call in an earlier argument, and pops it back. With a `register` parameter under a unary plus, the expression is the parameter as it arrived, and its push is the body's first instruction, right below the entry's pushes. The text doesn't show where the entry's pushes end and the body's begin. | For `int w1(register int a, register int b, register int c) { return g3(s1(), +b, +c) + 1; }`, with `s1` static, R10 under `-cpu=sh4 -optimize=1 -size` pushes R6 right below the entry's pushes of R14, R13 and PR. Every release from R10 to 5.1 R13 pushes R6 there and pops it in the slot of the call to `g3`, for size and for speed. |
| a pushed word that two pops take | Each copy of an exit pops the saved registers again. From R26 to 5.1 R13 two pops into R0 to R7 can take one word too, with calls below them: a pop can stand above its own push, as a pop can stand above the entry's pushes, and it then takes the word of an earlier push. | `tw3`, below: 5.1 R13 under `-cpu=sh4 -fpu=single -optimize=1 -speed` writes each arm's pop above the arm's push, and each takes the word `MOV.L R14,@-R15` pushed for `b`, with the calls to `g2` and `h2` below both. Every release from R26 to 5.1 R13 writes `tw3` so, for size and for speed, and R10 doesn't. |
| PR's push below a branch of the function above | SHC joins C functions with no return between them, and starts a static one at an `Lnn` label that only its comment marks, and that a direct object gives no name. R31, R32 and every 5.1 release also let a `void` function fall into the static function it calls last: under `-optimize=1 -size` each writes 27 of a file's 63 callers so, the `void` ones. R10 and R26 to R28 aren't known to: they keep a transfer in all 63, and no function end of their retained compiles falls. | For `void out1(int a, int b, int c) { if (pause_word == 0) in1(a, b, c); }` above `static void in1(int a, int b, int c) { vi(a); vi(b); vi(c); }`, R10 under `-cpu=sh4 -endian=little -optimize=1 -size` writes `BT L237`, `RTS` and `NOP`, then `in1`'s entry at `L237`, which pushes R14 and PR. R26, R32 and 5.1 R01, R04, R11 and R13 write it so too, under `-optimize=1 -size` and under `-optimize=1 -speed -inline=0`. For `void f3(int a) { { int i; for (i = 4; i; i -= 2) ; } s3(a); }` above `static void s3(int a) { v(); v(); }`, 5.1 R11 under `-cpu=sh4 -endian=little -optimize=1 -size -fpu=single` ends `f3` in `TST R5,R5` and `BF L758`, with no return and no branch to `s3`'s label `L239`, which `STS.L PR,@-R15` follows. So a push of PR below a conditional branch shows nothing past a label. |
| an `FMAC` that names FR0 twice | Every release from R26 to 5.1 R11 writes `FMAC FR0,FRm,FR0` and `FMAC FR0,FR0,FRn`, as wrong code. | `v_2` and `v_5`, [below](#the-fmac). |
| the entry registers | C passes nothing in R0 to R3 or FR0 to FR3: arguments go in R4 to R7 and FR4 to FR11, and a struct return's address on the stack. R10 and R32 read them all the same, for a variable C reads before it sets it, and R32 also in fully defined C. | `int f(int a, int b, int c, int d) { int x; x += a; x += b; return x + c + d; }` reads R1 by `ADD R4,R1` before any write of R1, in both releases and modes: as its first instruction in R10, and as its second, after `MOV R6,R0`, in R32. [The entry registers](#the-entry-registers) gives both cases. |

### What isn't established

That no probe writes a pattern doesn't show that SHC can't. The last column gives what each rule would rest on and wasn't read.

| candidate | what was seen | what wasn't read |
|---|---|---|
| a compare or a conditional branch after an odd number of `FSCHG`s | No function of [the FSCHG compiles](#the-fschg-compiles) holds `BT`, `BF`, `BT/S` or `BF/S` there. None of the matrices or of the random C holds a compare there. | R10 does write a `BRA` there, and SHCPEP's branch and common-code passes, which hold no test for an `FSCHG`, weren't read for their effect on runs ([what R10's runs hold](#what-r10s-runs-hold)). So of a loop inside a run inspect reads the `DT`, and not the compare or the branch. |
| a pair's move through `@Rn` after an odd number of `FSCHG`s | In every compiled text read, a pair's load there is `@Rn+` and a pair's store `@-Rn`: 135,108 loads and 120,876 stores in the matrices under `-extra=a=` alone. | How the template rows fix the mode, and SHCPEP's `prdecea`. |
| an `FTRV` whose vector no load fills | SHC writes `FTRV` from templates too, and the passes that leave the loads of `FIPR`'s template alone would carry a rule like `fipr-unloaded` for it. | The fifteen template rows that write an `FTRV`, and the stores of its result. |
| `CLRT` and `NEGC` | No probe or sweep writes either. CLRT's op, 0x8b, is no immediate, template row or byte constant in any stage of R10 or R32. | Every write that could make CLRT's op, and NEGC's. |
| R10's FPUL saves | In R10, FPUL's push and pop come from the same byte of the frame record as FPSCR's, and in R10's texts in the sweeps appear only in functions that return by `RTE` or end in `TRAPA`. | R10's other writers of FPUL. |
| PR's push below `BRA`, a call, a jump or a return | R10's scheduler ends a window at each of them as at a conditional branch ([pr-save-below-branch](#pr-save-below-branch)). In 216 functions of R10, R32 and 5.1 R11 and R13 that run 151 to 4,677 instructions before their first conditional branch, the push stands above the function's first branch of any kind, which in 176 of them is a `BRA` over a pool. | Where SHCASM may force a literal pool into straight-line code, behind a `BRA` of its own. A call, a jump and a return got no probes of their own. |
| a pushed word that two pops into R0 to R7 take, with a call below each and no push below either | In `tw3`, each pop that takes `b`'s word has a push through R15 below it, above the next label, branch, call and return. Of the 185 words that two such pops take in the 49 texts of `tw3` and of functions like it, with 13 to 20 divisions on an arm, none has two pops with no such push below. | A rule would rest on the scheduler moving a pop only inside a window that ends at each label and branch, which nobody read for a pop above its push, and on SHC fetching a pushed operand at one place, which nobody read in any release. |
| a pop into R0 to R3 of an argument pushed as it arrived | No compile found writes one with a call below it: C written to reach it keeps the argument in a saved register or the frame across the call, or pops a word pushed from R4 to R7, before any line wrote that register, back into R4 to R7. | Why, in any release. `tw3`'s pops show that a pop into R0 to R3 can take another push's word. From R31 on, with optimization on, SHC also pushes an argument as it arrived for a one-word frame, and makes a frame word's last read a pop: 5.1 R13 under `-cpu=sh4 -fpu=single -optimize=1 -size` ends `void u2(void) { int x = h1(); h2(); h3(x); }` in `MOV.L @R15+,R4`, `JMP @R3` and `LDS.L @R15+,PR`. In 5.1 R13's SHCPEP, the one read for it, that pop is only of a word an `ADD` made room for. |

### tw3

`tw3` bears on each proposed rule about pushed words and their pops. It pushes `b` for `g2` above its branches. On each of two arms the store needs the address of the float it adds to after fifteen divisions, and in the compiles the table above gives, the arm's pop stands above its push and takes the word pushed for `b`:

```c
extern int h1(void), h2(void), h3(int), g2(int, int);
extern float gf, gg, gh;
struct pad { unsigned long on, press; short x1, y1; unsigned char r, l; };
struct cam { float x, y, z; int ang_x, ang_y, ang_z; float distance, d2; };
extern struct cam *gc; extern struct pad gpad[2];
#define D15(e) ((e) / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv / dv)
#define D3(e) ((e) / dv / dv / dv)
int tw3(register int a, register int b)
{
    float dv = gg;
    unsigned short r0, r1, r2;
    r0 = ((short)gpad[0].r << 8) + 0x8000;
    r1 = ((short)gpad[0].l << 8) + 0x8000;
    r2 = ((short)gpad[1].r << 8) + 0x8000;
    a = g2(h1() ? (int)(gc->distance += (r0 + (int)(D15(gf))) * 0.0001f)
         : h3(1) ? (int)(gc->d2 += (r1 + (int)(D15(gh))) * 0.0001f)
                 : (int)(gc->z += (r2 + (int)(D3(gf))) * 0.0001f), +b);
    return a + h2();
}
```

### The entry registers

Two cases defeat a rule on reading R0 to R3 or FR0 to FR3 at the entry, and they answer different objections.

- **A variable C reads before it sets it.** With optimization on, a value C never sets and only reads compiles to a read of R15 or FR15, which SHCGEN names in its records, or of DR14 under R32's double precision, and the software doubles read a stack slot. A variable C rewrites in place before it sets it, as in `x += a`, takes the register the allocator gives the result: an argument register the function leaves free, then R0 to R3 or FR0 to FR3, a callee-saved register after its push, or a stack slot. In an interrupt function such a variable takes R4 to R7 and FR4 to FR11 first, then R0, FR0 or FR1, which hold the interrupted code's values. At `-optimize=0` every local lives in a stack slot.
- **Fully defined C.** R32 reads FR2 and FR3 before it writes them in C that sets every variable before it reads it: under double precision it moves `FADD DR2,DR4` above the writes of FR2 and FR3 in `double f(double a, double b) { double x = a; x = x / b + a; x = x / b + a; x = x / b + a; x = x / b + a; x = x / b + a; x = x / b + a; x = x / b + a; x = x / b + a; return x; }`.

### The FMAC

For

```c
extern float gf(void);
extern float gb;
float v_2(float *p) { return gf() + (p[0] - p[1]) * (p[2] + p[3]); }
float v_5(float *p) { return gf() * gb + (p[0] - p[1]) * (p[2] + p[3]); }
```

5.1 R11 under `-cpu=sh4 -fpu=single -optimize=1 -speed` writes `v_2` as below, and ends `v_5` with `FMOV.S @R3,FR0`, `FSUB FR3,FR1`, `LDS.L @R15+,PR`, `FMUL FR1,FR2` and `FMAC FR0,FR0,FR2`:

```
_v_2:                            ; function: v_2
                                 ; frame size=8
          MOV.L       R14,@-R15
          STS.L       PR,@-R15
          MOV.L       L242+2,R3  ; _gf
          JSR         @R3
          MOV         R4,R14
          MOV         #12,R0
          FMOV.S      @R14,FR1
          FMOV.S      @(R0,R14),FR3
          MOV         #8,R0
          FMOV.S      @(R0,R14),FR2
          MOV         #4,R0
          LDS.L       @R15+,PR
          FADD        FR3,FR2
          FMOV.S      @(R0,R14),FR3
          FSUB        FR3,FR1
          FMOV.S      FR1,FR0
          FMAC        FR0,FR2,FR0
          RTS
          MOV.L       @R15+,R14
```

Both are wrong code. `gf`'s result is in FR0 below each call, and nothing reads it before `FMOV.S FR1,FR0` and `FMOV.S @R3,FR0` write FR0. So `v_2` returns the product plus its first factor, with no `gf()` in it, and `v_5` the product plus the square of `gb`. Each release from R26 to 5.1 R11 writes these two `FMAC`s, for speed and for size, and R26, R32 and 5.1 R04 and R11 write both forms at `-optimize=0` and under `-code=machinecode` too. 5.1 R13 writes neither under any of those options: it copies `gf`'s result to FR12 first, and writes `FMAC FR0,FR2,FR12` and `FMAC FR0,FR12,FR2`. R10 writes no `FMAC`, for this C or in any compile read: its SHCGEN holds the code that builds one behind a test of one bit of a tree node's record (`0x406004`), and none of its byte stores sets that bit. Its word stores and block copies weren't traced.

The cause was read in SHCGEN, in the code that gives an `FMAC`'s three operands their registers: whole in 5.1 R13, and in R11 at the step that differs. One factor takes FR0. Before it does, a step tries to move an operand out of a scratch register that a later operand uses, and either other operand out of FR0. It asks the float selector for another register, with a mask of the registers to exclude. Up to 5.1 R11 the mask starts at 0, and in R13 at FR0: at `0x41a3cd`, R11's `shcgen.exe` holds `xor ebp,ebp` and R13's `mov ebp,0x10000`. With FR0 not excluded the selector can hand FR0 back, and in the compiles it does where the other operands take up FR1 to FR3. The operand then stays in FR0, and the FR0 operand is written over it. R13's `shcgen.exe` with that one immediate set to 0 compiles `v_2` and `v_5` to R11's text. The selector was read in R13 alone, without the classifier that gives it each register's class. A script finds the step in each release from R10 to 5.1 R13 and the immediate in R13's alone, and Hitachi's history of 5.1 lists under R13 a case where code that uses `FMAC` destroyed FR0.

Ten releases write these forms, so no rule reads an `FMAC`'s operands, though 5.1 R13 isn't known to write either form and R10 isn't known to write an `FMAC`.

## The investigation record

### The inter-module optimizer

Under `-optimize=same_code`, 5.1's inter-module optimizer writes the witnesses of `fipr-unloaded`, `fipr-shared` and `pr-save-below-branch` from C alone. That is a limit on what a witness claims, not a rule. The three examples below show why none of those witnesses, alone, shows that a linked image's function was written in assembly.

5.1 R08, R11 and R13 ship `optlnksh.exe` and `optsh.exe`, the "SH SERIES INTER-MODULE OPTIMIZER Ver. 1.1": Release03 with R08, and Release05 with R11 and R13, the same two files in both. 5.0 R10 to R32 and 5.1 R01 to R04 ship neither. The optimizer links objects compiled with `-goptimize`, which makes the compiler write a supplementary file for each, `shciop/NAME.iop`. Under `-optimize=same_code`, "unify common code", it moves a block that stands twice or more in a module into a routine of its own, `_com_optN`, and in place of each copy writes `STS.L PR,@-R15`, `BSR`, `NOP` and `LDS.L @R15+,PR`. No compiler wrote that routine, and the linked module says so only by its name: the module's symbols and its map hold `_com_optN`, and an image converted from the module holds no name. A block that opens with a template's `FIPR` becomes a function with the `FIPR` and none of its loads.

**A routine with a `FIPR` and no load.** For `o10.c`, with `ext` defined in another file:

```c
extern void ext(void);
float t(float *a, float *b, float *c, int k) {
  float r = 0.0f, s;
  ext();
  s = k ? _builtin_fipr(a, b) : _builtin_fipr(a, c); r += s * s * s + s;
  ext();
  s = k ? _builtin_fipr(b, c) : _builtin_fipr(c, a); r += s * s * s + s;
  ext();
  s = k ? _builtin_fipr(c, c) : _builtin_fipr(b, a); r += s * s * s + s;
  ext();
  return r;
}
```

5.1 R13 under `shc o10.c -objectfile=o10.obj -code=machinecode -cpu=sh4 -endian=little -optimize=1 -speed -fpu=single -goptimize` keeps the loads of each `?:`'s two arms and shares one `FIPR` under a label, three times alike. `optlnksh -optimize=same_code -samesize=8 -information -subcommand=o10.sub`, whose file names the two objects and places `P` at `H'8C010000`, prints `** 0220 SAME_CODE OPTIMIZE:o10._com_opt1 IS CREATED` and `** 0240 o10._t IS OPTIMIZED`. The linked module holds one `FIPR` where the object held three, in a routine of six instructions and a return:

```
8c01010c  FIPR FV4,FV0              ; _com_opt1
8c01010e  FMOV.S FR3,FR4
8c010110  FMUL FR4,FR3
8c010112  FMOV.S FR4,FR0
8c010114  FMOV.S FR4,FR2
8c010116  FMAC FR0,FR3,FR2
8c010118  RTS
8c01011a  NOP
```

`_com_opt1` holds `FIPR FV4,FV0` and no load: as a text, it shows `fipr-unloaded`, naming all eight registers, for a module compiled from C alone.

**Two products with one set of loads.** `o11.c` is `o10.c` with a fourth pointer `d`, `float t(float *a, float *b, float *c, float *d, int k)`, and `r += s * _builtin_fipr(d, d);` in place of each `r += s * s * s + s;`, so the block below the shared `FIPR` holds a whole template too. Under the same commands the optimizer makes:

```
8c010120  MOV R14,R2                ; _com_opt1
8c010122  MOV R14,R3
8c010124  FIPR FV4,FV0
8c010126  FMOV.S @R2+,FR0
8c010128  FMOV.S @R3+,FR4
8c01012a  FMOV.S @R2+,FR1
8c01012c  FMOV.S @R3+,FR5
8c01012e  FMOV.S @R2+,FR2
8c010130  FMOV.S @R3+,FR6
8c010132  FMOV.S FR3,FR14
8c010134  FMOV.S @R2+,FR3
8c010136  FMOV.S @R3+,FR7
8c010138  FIPR FV4,FV0
8c01013a  FMOV.S FR3,FR0
8c01013c  RTS
8c01013e  NOP
```

Two `FIPR FV4,FV0` and one load of each register: as a text, `fipr-shared`, naming all eight.

**A push of PR below a branch.** `void f(int k, int *p)` runs `p[0] = p[1] * 3 + p[2] * 5; p[3] += p[0]; p[4] ^= p[5];` under `if (k & 1)`, under `if (k & 2)` and under `if (k & 4)`, with a call between them. Compiled by 5.1 R04, R08, R11 and R13 and linked, each of the four modules holds `TST #H'02,R0`, `BT`, `STS.L PR,@-R15`, `BSR`, `NOP` and `LDS.L @R15+,PR` where the second block stood: `pr-save-below-branch`'s witness, in a function compiled from C.

**Which releases.** Each 5.0 release, R10 to R32, refuses `-goptimize` with error 3305, and objects that R10, R26 and R32 compiled without it gave no routine. 5.1 R01 takes the option and writes no supplementary file, and gave no routine. 5.1 R03 writes a file that both optimizers refuse, with error 3060. The objects of 5.1 R04, R08, R11 and R13 each gave `_com_opt1` through Release03, through R11's Release05 and through R13's. The 6.0 AD files here hold R13's two optimizer files, byte for byte, beside a linker of 6.0 AD's own, `optlnk.exe`, the "Optimizing Linkage Editor Ver7.0", whose usage lists `-optimize=same_code`, "Unify common code", too. That linker refuses a 5.1 R13 object with error L2200. No link of 6.0 AD's own objects was tried: 6.0 AD compiled nothing here.

**The modules tried.** Each rule was run over ten modules the optimizer rewrote, `o10`'s and `o11`'s among them, of objects that 5.1 R04, R08, R11 and R13 compiled. Each was written as text from its bytes with a label at each branch's target and at each function's entry. No other rule showed a witness in them. The routines the optimizer made name neither R15 nor PR, and each ends in `RTS` and `NOP`; no 5.1 release writes `FSCHG`. That is a finding about those ten modules, not a bound on what the optimizer can make.

**What eleven probes showed.** Nothing of the optimizer was read in `optsh.exe`, and what it does rests on eleven probes. One working case shows that a link can make a witness from C. The probes' other observations are of these probes alone:

- It needed the supplementary file: a 5.1 R13 object compiled without the option gave no routine.
- It took whole blocks, from a call, a branch or a label to the next. Four blocks that end in the same eight loads and `FIPR` and differ above them stayed where they were.
- It took blocks only from functions that save PR, and made one routine a run.
- Each of the seven routines it made ends in `RTS` with `NOP` in the slot. Two hold a template whole, eight loads and their `FIPR`, and one holds eight loads alone: those three show no witness.
- It takes `-samesize=8` and refuses 4 with error 2730, and with no `-samesize` it left the 12-byte block above alone. With no `-optimize` option it made no routine.

**What it means for a text.** inspect reads text, not a linked module, and no label's name, so it can't tell that a function is such a routine, even one named `_com_opt1`. A text SHC wrote, and the listing of an object it wrote, come before any link. A text written from a linked image's bytes needs a reason of its own that the image went through no such link.

### Populations

The **retained compiles** are compiles nobody wrote to reach a rule: `-code=machinecode` listings, which became text, and `-code=asmcode` text, of every release from R10 to 5.1 R13. The family compiles read them all. The rules added later read those still on disk on 2026-11-19, every text in the cache of the decompilation shckit grew out of, as it stood that day, among them, and each rule gives the count it read.

#### The sweeps

2,181 C functions in 100 files, written to exercise control flow, frames, constants and floating point, went through 3,684 compiles by R10 and R32. Each compile wrote `-code=asmcode` text, or a `-code=machinecode` object whose listing became text.

| for the SH-4 | R10 | R32 |
|---|---|---|
| optimization | `-optimize=0` and 1, for size and for speed | `-optimize=0` and 1, for size and for speed |
| build | an SDK build's `-double=float -size -extra=a=400` and the options that go with them | `-fpu=single`, `-fpu=double` or no `-fpu` |
| endianness | little and big | little and big |
| one at a time | `-pic=1`, `-inline`, `-loop`, `-macsave=1`, `-rtnext`, `-abs16=all` or `-align16` | `-pic=1`, `-denormalize=on`, `-round=nearest`, `-loop`, `-inline` or `-macsave=1` |

R10 also compiled them for `-cpu=sh1` to `sh3e`, and R32 for `-cpu=sh3`. The rules cite two populations, from two passes over these compiles:

- **The first pass: the compiles' texts.** check read 3,321 of them, and refused 231 at first: for the `.DATAB` lines SHC writes for a partly initialized aggregate or a `#pragma gbr_base` variable, and for a pool right after the `TRAPA` that ends a `tn=` function. In the constants sweep inspect read copies that write each `.DATAB` line as zero `.DATA` items. inspect read every function of the other 3,090 texts, without `--sz` and with `--sz 0`: none of the 139,278 inspections found a witness. Those inspections ran each rule only on the releases it was read for, so the stack rule read R10's texts alone, and `small-constant` and `fpscr-save` too. The family compiles run those rules on every release.
- **The later pass: the texts in the sweeps' directories.** check now reads both such `.DATAB` lines and a pool right after a `tn=` function's `TRAPA`, and passes all 5,462 texts in the sweeps' directories, copies and cut-down cases among them. 2,901 of them are R10's, and 1,408 have listings. What the later pass adds is the texts check had refused: of the 536 it refused before, inspect read the 4,581 functions the same way, and none of the 8,980 inspections found a witness.

#### The family compiles

C put through each release from 5.0 R10 to 5.1 R13, and every function read, without `--sz` and with `--sz 0`, with the rules that existed then: every rule but `cmp-str`, `integer-constant`, `pr-save-below-branch`, `fschg-slot`, `fschg-dt`, `fschg-stores`, `fschg-register-moves`, `fipr-unloaded` and `fipr-shared`. `fschg-pairs` was among the rules run. 6.0 AD isn't among the releases. There are two populations:

- **Probes.** C written to reach each rule: the vector, FSCA and system builtins, float words and constants, chained divisions, interrupt functions and their stack switches, frames and mixed float and double code. It went through `-optimize=0` and 1, for size and for speed, under no `-fpu`, `-fpu=single`, `-fpu=double`, `-fpu=single -denormalize=on` and `-double=float`, in both modes, R10 under the first and the last alone: it has no `-fpu`, `-denormalize` or `-round`. One at a time, it also went through `-cpu=sh1` to `sh3e`, `-pic=1`, `-macsave=1`, `-round=nearest`, `-round=zero`, `-loop`, `-inline`, `-rtnext`, `-abs16=all`, `-align16`, `-endian=big`, `-division=cpu`, `-extra=a=400`, `-extra=a=800` and `-debug`.
- **Retained compiles.** C nobody wrote to reach a rule.

| release | retained texts | functions | probe texts | functions |
|---|---|---|---|---|
| 5.0 R10 | 530 | 4,509 | 307 | 3,418 |
| 5.0 R26 | 15 | 202 | 658 | 6,666 |
| 5.0 R27 | 3 | 70 | 668 | 6,774 |
| 5.0 R28 | 28 | 233 | 661 | 6,683 |
| 5.0 R31 | 120 | 326 | 663 | 6,737 |
| 5.0 R32 | 3,172 | 23,754 | 669 | 6,806 |
| 5.1 R01 | 92 | 1,298 | 616 | 6,700 |
| 5.1 R03 | 85 | 1,304 | 661 | 6,798 |
| 5.1 R04 | 716 | 9,207 | 672 | 6,878 |
| 5.1 R08 | 118 | 1,345 | 637 | 6,481 |
| 5.1 R11 | 998 | 12,419 | 651 | 6,577 |
| 5.1 R13 | 2,065 | 21,383 | 650 | 6,633 |

In these 153,201 functions, inspect found no witness of those rules outside inline text. They hold 3,654 `FIPR`s, 10,083 `FTRV`s and 3,213 `FSCA`s with the templates' operands alone, and every `FSCHG` among them is R10's.

Four rules took their present form from these compiles: `small-constant`, `integer-constant`, `stack-written` and `return-above-entry`. For those four the compiles confirm the form rather than test it, and C nobody tried can still refute it. What shaped them is C written to reach them: no retained compile loads a word from 0 to 127 by `MOV.L`, none of those still on disk loads one up to 32767 outside inline text, and none moves a stack switch or takes R15 above the entry on a path the stack rule reads. `integer-constant` wasn't run on these compiles: what they show of loads shaped it, beside [its own census](#integer-constant), which both narrowed and tested it.

The stack rule reads less than the instruction rules do. It read 80,762 of the 153,201 functions with no limit. It stopped at a call in 61,182 and at another limit in 11,257, and for those the stack witnesses say nothing past that line: a function read only up to its first call is not one cleared of a stack witness. So `return-above-entry` and `return-below-entry` rest mostly on the leaf functions and the paths before a first call, where `stack-written` and `zero-displacement` read every instruction.

#### The FSCHG compiles

C written to put an instruction in or beside a run, the lines after an odd number of `FSCHG`s, compiled by R10, the one release known to write `FSCHG`. `fschg-slot`, `fschg-dt`, `fschg-stores` and `fschg-register-moves` rest on these compiles beside R10's reading. `fschg-pairs` came before them, and they weren't read for it: [its own coverage](#fschg-pairs) is the sweeps and 202 more texts.

- **Probes.** 160 functions in four files call each of the eleven builtins whose templates write `FSCHG`: last in a function and before each kind of return, in arms, `switch` cases and loops of each form, beside float arguments, stores and writes of FPSCR, and in interrupt functions and `#pragma inline` wrappers.
- **Matrices.** R10 compiled the probes under the options of [the family compiles'](#the-family-compiles) probes, 124 texts, and under 27 values of `-extra=a=`, each single bit from 1 to 80000 among them, at `-optimize=0`, `-optimize=1 -speed` and `-optimize=1 -size -double=float` in both modes, 648 texts.
- **Random C.** 150 files of 20 to 30 functions drawn from the eleven builtins with 38 pointer and 18 matrix operand forms, beside float and integer statements, arms, loops, `switch`, early returns, `goto` and calls. R10 compiled them under 69 sets of options: 3,030 texts of 76,920 functions and 5,338,564 `FSCHG`s, and 30 `-code=machinecode` listings of six of the files.
- **`-extra`'s keys.** `-extra` takes nine keys, `reg`, `temp`, `asm`, `pep`, `gen`, `back`, `mdl`, `frt` and `cnt`, and `a` is `asm`. The probes and one random file went through `-optimize=1 -speed` with each single bit of each key: 1,728 compiles.
- **The other releases.** Each release from R26 to 5.1 R13 compiled the probes under the first options, and three more random files under three sets of options, in both modes, with no `FSCHG`.

inspect read each function that holds an `FSCHG`, cut at SHC's `; function:` comments, without `--sz`, in the texts above, those of each rule's own probes, 87 more of R10's that were compiled for other rules, the probes of the family compiles, and the 8,579 retained texts still on disk. That is 21,031 distinct texts of 307,178 functions, 91,754 of which hold an `FSCHG`, 4,811,243 `FSCHG`s in all. That count is over distinct texts, and the random C's 5,338,564 over its 3,030 texts; what separates the two isn't recorded here. 4 of the texts, compiled under `-debug`, went through as copies without the `.LINE` lines check refuses.

| rule | witnesses in inline text | witnesses at a line R10 compiled below inline text, in a text drop-inline-align patched |
|---|---|---|
| `fschg-slot` | 45 | 1, an `FSCHG` below an inline `BRA` |
| `fschg-dt` | 72 | 1, a `DT` between two inline `FSCHG`s |
| `fschg-stores` | 386 | 2, stores between two inline `FSCHG`s |
| `fschg-register-moves` | 541 | 6, copies behind an inline `FSCHG`, in the two texts drop-inline-align patched |

The stack rule reads less of these functions than `fschg-slot` does. Leaving out `stack-unknown`, which doesn't stop the count and which is the first limit of every function of the random C, it read 23,188 of the 25,450 functions outside the random C with no limit, and stopped at a call in 1,791 and at another limit in 471. In the random C's 30 listings and every twelfth of its texts, 250 texts in all, it read 4,112 of the 6,080 functions with no limit, and stopped at a call in 1,344 and at a jump in 624. For those, the rules that read the count say nothing past that line.

#### The FIPR compiles

C written to part a `FIPR FV4,FV0` from its template's loads, compiled by each release from 5.0 R10 to 5.1 R13. `fipr-unloaded` and `fipr-shared` rest on these compiles beside the readings.

- **Probes.** 121 functions in four files: vectors from arguments, registers, structs and globals; the builtin twice on shared pointers; in arms, loops and around `goto`; after each other vector builtin; with sixteen to thirty-six divisions or twenty square roots around it; stores through the template's pointer; one vector shared by three products; dead calls; and functions long enough for a pool to break them.
- **Options.** `-optimize=1 -speed`, `-optimize=1 -size` and `-optimize=0`, each under no `-fpu`, `-fpu=single`, `-fpu=double`, `-fpu=single -denormalize=on` and `-double=float`, in both modes, R10 under the first and the last alone. One at a time over `-optimize=1 -speed`: `-pic=1`, `-macsave=1`, `-round=nearest`, `-round=zero`, `-loop`, `-inline`, `-inline=200 -nestinline=4`, `-noinline`, `-rtnext`, `-abs16=all`, `-align16`, `-endian=big`, `-division=cpu`, `-extra=a=400`, `800`, `1000` and `1800`, `-debug`, and `-cpu=sh3e`, `sh3` and `sh2`. Six option sets of games' builds, in both modes. And each single bit of `-extra=a` from 1 to 8000 but 8, SHCASM's dump bit: under it R26, R27 and R28 wrote no text, and each release from R31 to 5.1 R08 ran to its time limit on the file of chained divisions. Of the other fifteen bits' compiles one timed out, R28's of one file under bit 80. Every release that takes `-fpu=double` refuses the builtin under it, and every release refuses it under `-cpu=sh2`, `sh3` and `sh3e`, with error 2804. R10 has no `-round`. The 4,559 compiles left 3,211 texts.
- **A second round**, written to break the rules after the first found nothing: 548 functions with a `FIPR` before a return among joins and loops, unusual operands, interrupt functions and register pragmas, a `FIPR` as the slot candidate of branches over 4 to 700 statements, pointers advanced in C as the template does, and 360 generated functions that nest arms, loops, switches and calls around the builtin. They went through 30 sets of options, not every file under each, two of them as `-code=machinecode` listings. R10, R26 and R13 refuse the builtin under `-cpu=sh1`, `sh2`, `sh2e`, `sh3` and `sh3e`. The 1,986 compiles left 1,923 texts.

inspect read each function that holds a `FIPR`, cut at SHC's `; function:` comments, without `--sz`. A compiled function is one that holds no inline text.

| population | texts | functions | compiled functions with a `FIPR FV4,FV0` | `FIPR FV4,FV0` in them |
|---|---|---|---|---|
| the probes | 3,211 | 93,159 | 90,260 | 263,537 |
| the second round | 1,923 | 72,610 | 72,397 | 996,387 |
| the probes of [the FSCHG compiles](#the-fschg-compiles), as each release compiled them | 3,092 | 109,880 | 6,174 | 6,860 |
| the probes of [the family compiles](#the-family-compiles) | 7,513 | 77,151 | 2,576 | 3,542 |
| the retained compiles still on disk | 8,579 | 75,843 | 26 | 100 |

None of the 171,433 compiled functions with a `FIPR FV4,FV0` shows `fipr-unloaded` or `fipr-shared`. In the retained compiles `fipr-unloaded` shows in 40 functions and `fipr-shared` in 41, 31 of them the same, each at a `FIPR` that is inline text.

### Release coverage

| release | read | compiled |
|---|---|---|
| 5.0 R10 | every rule, the frame argument unfinished, of `integer-constant` only how integer constants are loaded, and of `pr-save-below-branch` the entry and the scheduler's windows | [the sweeps](#the-sweeps), [the family compiles](#the-family-compiles), [the FSCHG compiles](#the-fschg-compiles), [the FIPR compiles](#the-fipr-compiles) |
| 5.0 R32 | the opcode rules, of `cmp-str` only what scripts read, `fipr-registers`, `ftrv-registers`, `zero-displacement`, the scheduler, and for `fipr-unloaded` and `fipr-shared` the template's rows and the tests of four of SHCPEP's passes | [the sweeps](#the-sweeps), [the family compiles](#the-family-compiles), [the FSCHG compiles](#the-fschg-compiles), [the FIPR compiles](#the-fipr-compiles) |
| 5.0 R26, R27, R28, R31 and 5.1 R01, R03, R04, R08, R11, R13 | the encoder for `rotcl`, `rotcr`, `swap`, `dmuls` and `dmulu`, the form rows for `FSCHG`'s word, each stage's text, by script what `cmp-str` names, in 5.1 R11 part of `pr-save-below-branch`'s entry and windows, for `fipr-unloaded` and `fipr-shared` the template's rows and the tests of four of SHCPEP's passes, and for `fipr-shared` the routine that fills a conditional branch's slot in R26 and 5.1 R13 | [the family compiles](#the-family-compiles), [the FSCHG compiles](#the-fschg-compiles), [the FIPR compiles](#the-fipr-compiles) |
| 6.0 AD | the form rows for `FSCHG`'s word, in a `shcasm.exe` that is 5.1 R13's file, and of `cmp-str`, `fipr-unloaded` and `fipr-shared` what was read in 5.1 R13's `shcgen.exe`, `shcpep.exe` and `shcasm.exe`, which are its files too | nothing |
| any other release | nothing | nothing |

`cmp-str`, `integer-constant` and `pr-save-below-branch` also rest on compiles of their own, which each gives. For the builtins, carrying a rule across releases is inference. The releases from R26 to 5.1 R13 name the same builtins, and R10 differs only in `_builtin_fschg`, `_builtin_frchg`, `_builtin_fabs` and `_builtin_sqrt`. In the compiles inspected for these rules, no release writes a witness outside inline text. A release can still differ in code nobody read, and a later release can add a builtin.

### Binaries

An address in SHC's stages is a virtual address under image base 0x400000, in R10's unless the text names another release. R10's `shc.exe`, which the frame argument cites once, has no hash here.

| release | stage | SHA-256 |
|---|---|---|
| 5.0 R10 | `shcfrt.exe` | `e3223c795644fd137c3ac400440d7e31bd67740bb76890e2f6f50feee5412ec4` |
| 5.0 R10 | `shcmdl.exe` | `00ee4f7220cb65d3bed2e3d7cb5c687a3c06e97b5e432470c7d7cb7584ac377b` |
| 5.0 R10 | `shcgen.exe` | `9963ce29e1c9c1d9b5756a0b703332cbd23cee849805ebea8a967fe48929e789` |
| 5.0 R10 | `shcpep.exe`, `shcasm.exe` | as patches.md's [evidence base](patches.md#evidence-base) gives them |
| 5.0 R26 | `shcpep.exe` | `b0e84ed65a4b493cc83a11feef89da97bae14c4680b93e68423752f3f4cdc2de` |
| 5.1 R11 | `shcgen.exe` | `113c15b4e89b1ac4dd1d1c0d381c2e8378e98e04e54c5d98bad1950f45915ac3` |
| 5.1 R11 | `shcpep.exe` | `1844dde96e8f4ccf9e1ade6f66db0cea0e656e8ca51224387f4facb55041c744` |
| 5.1 R11 | `shcasm.exe` | `f2435048eedf28b64813c128a5f5395c2ca7a49d00d0859233a47f5f100d859b` |
| 5.1 R13 | `shcgen.exe` | `98882d4f2019dab173a5c485211f359f30bb5320494cacbcc6bdd1f0b424f5d3` |
| 5.1 R13 | `shcpep.exe` | `a1c2b7f8c47b8839dff5dfce3d975159ab6e34392815bfe9834c8cad174ce0ba` |
