<div align="center">

<a href="https://muneeb12011.github.io/palimpsest-demo/"><img src="media/hero.gif" width="100%" alt="The bytes of a compiled program are scraped away to show the C code recovered from them. Lost the source code? Palimpsest recovers it from the program."></a>

# Palimpsest

**It takes a compiled program whose source code is lost, writes C that does the same job, and tests every recovered function against the original.**

<a href="https://github.com/muneeb12011/zuvo/releases/latest"><img src="media/try-zuvo.png" height="60" alt="Try Zuvo for free"></a>

[Open the interactive version](https://muneeb12011.github.io/palimpsest-demo/) · [What we built](#what-we-built-ourselves) · [Results](#results) · [Limits](#what-it-cant-do)

</div>

## See it work

Everything below is recorded from real runs. One small checksum function goes through every stage, from raw bytes to tested C.

**1. The disassembler reads every byte, in 64-bit and 32-bit code.**

<img src="media/disassembler.gif" width="100%" alt="Palimpsest's own disassembler reading one function, instruction by instruction, first as a 64-bit build and then as a 32-bit build">

**2. The emulator runs the function without starting the real program.** Given the word "Zuvo", the 64-bit original, the 32-bit original and the recovered C all give the same answer: `db9d168f`.

<img src="media/emulator.gif" width="100%" alt="The emulator stepping through the function on the word Zuvo while the checksum changes, ending at db9d168f">

**3. The decompiler turns instructions into exact steps, then into C.**

<img src="media/decompiler.gif" width="100%" alt="Four groups of instructions becoming four lines of recovered C">

<details>
<summary><b>See the whole recovered function</b></summary>

This is Palimpsest's own output, with no AI. The name `sub_12c0` comes from the function's address, because the original name is gone.

```c
uint64_t sub_12c0(uint64_t a1, uint32_t a2)
{
    uint32_t v2 = 0, v4 = 0;
    uint64_t v3 = 0;

    if ((int32_t)a2 <= 0) {
        return 0x811c9dc5ull;
    }
    v2 = 0x811c9dc5u;
    v3 = a1 + (uint64_t)(int64_t)(int32_t)a2;
    do {
        v4 = (uint32_t)M8(a1);
        a1 = a1 + 1;
        v2 = (v2 ^ v4) * 0x1000193;
    } while (v3 != a1);
    return (uint64_t)v2;
}
```

It matches in tests: 214 inputs tried, reaching all 5 code blocks and all 4 branch directions.

</details>

## Plant a bug and see if it gets caught

We changed one detail at a time in recovered code and asked the checker to compare it with the original. Two of these eight bugs got past it.

| Planted bug | Change | Result |
|---|---|---|
| Shrink the discount tenfold | `/ 100` to `/ 1000` | Caught |
| Make 1900 a leap year | `return 0` to `return 1` | Caught |
| Forget that tabs separate words | `c == '\t'` removed | Caught |
| Start the discount one cent early | `total > 10000` to `total >= 10000` | **Missed** |
| Read one byte too many | `i < length` to `i <= length` | Caught |
| Skip the first item | `i = 0` to `i = 1` | Caught |
| Use 200 years in place of 400 | `year % 400` to `year % 200` | **Missed** |
| Change the starting value by one | `2166136261` to `2166136260` | Caught |

In the [interactive version](https://muneeb12011.github.io/palimpsest-demo/) you can pick each bug and read the checker's answer.

## What we built ourselves

The analysis engine is 20,813 lines of Python with no outside libraries, covered by 796 automated tests.

| Part | What it does | How it was checked |
|---|---|---|
| **Disassembler** | Turns raw bytes into instructions, 64-bit and 32-bit | 1,898,907 of 1,898,947 instructions print the same as in GNU objdump, across 36 Linux programs and libraries |
| **Lifter** | Breaks each instruction into exact small steps | 0 differences from a real processor in 46,080 random 64-bit test runs |
| **Emulator** | A processor in software, with its own memory, stack and heap | Models about 320 C library and Windows functions |
| **Decompiler** | Finds variables, types, loops and conditions, then writes C | 336 of 336 test builds gave the same results after compiling again |
| **Checker** | Compares the original and the recovered function | Caught 1,017 of 1,128 planted bugs in functions that match in tests |
| **File readers** | Open Windows and Linux programs, even damaged ones | Tested on 3,900 damaged files. The 16 crashes and hangs this found were fixed |

We did not write the C compiler. Palimpsest uses gcc, clang or Zig to compile the recovered C for testing.

## Results

<img src="media/results.gif" width="100%" alt="2,511 squares filling in, one per tested function: 2,036 match in tests, 371 partly checked, 47 mismatches, 57 not tested">

| Builds | Functions | Match in tests | Partly checked | Mismatch | Not tested |
|---|---:|---:|---:|---:|---:|
| 64-bit (gcc, MinGW, Microsoft) | 1,562 | 1,279 (82%) | 213 | 40 | 30 |
| 32-bit (gcc, MinGW) | 949 | 757 (80%) | 158 | 7 | 27 |

A match means no test showed a difference. It isn't a guarantee. In partly checked functions the checker caught only 107 of 188 planted bugs, so treat that status as a warning.

## What it can't do

- Bring back original names and comments, which are gone from a stripped program.
- Recover C++, Rust, Go or .NET, or programs that are packed or scrambled on purpose.
- Fully check every large, complicated function.
- Decide what you may recover. Use it on your own programs, or where the licence or owner allows it.

## Want to use this? Try Zuvo.

Zuvo is an AI agent for your Windows PC. It's free to download and use, and its built-in free AI has shared daily limits. Palimpsest is built to plug into it. Recovering lost source code inside Zuvo is planned for its next update.

<a href="https://github.com/muneeb12011/zuvo/releases/latest"><img src="media/try-zuvo.png" height="60" alt="Try Zuvo for free"></a>

---

This repository holds only the demo page. Palimpsest's source code is not included. Results were measured in December 2026 on zlib's inflate, xxHash, LZ4, divsufsort and libLBFGS, which were kept aside for measuring. The page's screenshots show <a href="https://github.com/DaveGamble/cJSON">cJSON</a> by Dave Gamble and contributors, MIT licence.
