<a href="https://github.com/semify-eda/fstdumper/releases/latest">
<img align="right" src="https://github.com/semify-eda/fstdumper/actions/workflows/compile.yml/badge.svg">
</a>

# fstdumper
Verilog VPI module to dump FST (Fast Signal Trace) databases

![fstdumper overview](doc/fstdumper_overview.svg)


> FST: Fast Signal Trace. This format is a block-based variant of IDX which is designed for very fast sequential and random access. FST has been designed to handle extremely large designs efficiently.

# Overview

The aim of this project is to provide a unified VPI module working on most simulators that provide extensive VPI support to dump waveforms in the `.fst` format. The resulting `.fst` file can than be opened and viewed using the [GTKWave](http://gtkwave.sourceforge.net/) waveform viewer.

But why? Proprietary simulators usually bring with them their own proprietary waveform formats. While VCD (Value Change Dump) is supported by if not all simulators, it is not very efficient in terms of space and performance. That's where `fstdumper` comes in: the idea is to reduce reliance on proprietary waveform formats by providing the ability to use an open, efficient format such as FST.

For the dumper itself the excellent implementation from [Icarus Verilog](https://github.com/steveicarus/iverilog) has been adapted to work on other simulators too. Some iverilog specific features therefore had to be removed.

## Simulator specific bits

Some simulators support more of the VPI standard than others. This means that certain features of the dumper which rely on VPI constructs that aren't supported on all target simulators need to be disabled.

There is the possibility to enable simulator specific features by using defines:

Config file `/src/include/config.h`

```
#define ICARUS_VERILOG
```

# VCS

```
make fstdumper.so
vcs -full64 -sverilog +vpi -load /path/to/fstdumper.so -debug_access+r ...
```

`-debug_access+r` is enough. The dump starts from the usual tasks, or from a
scope list file:

```
$fstDumpfile("dump.fst");
$fstDumpvars(4, top);                 // depth, scope
$fstDumpvarsByFile("dump_scopes.txt"); // same text format as $fsdbDumpvarsByFile
```

`$fstDumpvarsByFile` reads `[+option]* [depth] instance_name` per line, `#`
starts a comment, and depth 0 or no depth means all levels. FSDB `+options`
are ignored with a warning. Plain and gzip-compressed files are accepted.

Run-time environment variables:

| Variable | Effect |
|---|---|
| `FST_PARALLEL=1` | compress and write FST blocks on a separate thread |
| `FST_VERBOSE=1` | name every object that cannot be dumped (unpacked arrays/structs, strings, ...) |
| `FST_DUMP_CELLS=1` | also descend into `` `celldefine `` instances |

Enums and packed structs/unions are dumped as vectors. Interfaces, unpacked
arrays and unpacked structs are not dumped.
`` `celldefine `` instances are skipped, as FSDB does: vendor memory models are
gate-level netlists that can add hundreds of millions of scopes, and
`-debug_access+r` does not expose the signals declared in a cell.

# Example usage

```
module top;

logic clk;

initial
  begin
    $display("fstdumper!");
    clk = 1;
    
    $fstDumpfile("top.fst");
    $fstDumpvars(0, top);
    $fstDumplimit(1000);
    
    # 5 $fstDumpall;
    # 5 $fstDumpflush;
    # 5 $fstDumpoff;
    # 5 $fstDumpon;
    # 5 $finish;
  end

always #1 clk = ~clk;

endmodule
```

# Compiling

Compiling the `fstdumper` shared library is as easy as issuing:

```
make fstdumper.so
```

## Example Simulation

An example for the **Icarus Verilog** simulator can be run with:

```
make simulation-iverilog
```

An example for the **Cadence Xcelium** simulator can be run with:

```
make simulation-xrun
```

## Known limitations (VCS)

Measured on a large SoC test with VCS, against FSDB dumping the same scope:

| Dumped vars | FST CPU vs FSDB | FST size vs FSDB |
|---|---|---|
| ~0.4M | about the same | 0.41x |
| 3.5M | +46% | 0.65x |
| 23M | 5.4x | 1.15x |
| 600M (full depth) | not feasible | - |

- Run time grows with the number of dumped vars: every var gets its own
  `cbValueChange` callback, so each value change costs a VPI callback and a
  value read. FSDB does not go through VPI. Keep the dump to a few hundred
  thousand vars (a depth limit or `$fstDumpvarsByFile`).
- Registering the callbacks runs at about 22k vars/s and takes about 450 bytes
  per var, so a dump of hundreds of millions of vars does not finish.
- File size is not the bottleneck; FST stays within about 1.2x of FSDB.
- Tools that load the whole FST also scale with it: a 23M-var FST opens in a
  viewer, but whole-file batch analysis can need hundreds of GB of memory.

# Compatibility Matrix


| Simulator       | Version               | Status |
|-----------------|-----------------------|--------|
| Icarus Verilog  | Version 11.0 (stable) | works  |
| Cadence Xcelium | 19.09-s001            | works  |
| Cadence Xcelium | 18.03-s007            | works  |
| Mentor/Siemens Questa       | 10.7                  | WIP    |

You too can contribute by testing `fstdumper` on other simulators or other versions of these simulators. Any help is very much appreciated!

# Contributing

Contributing in this projects follows the usual guidelines:

- Fork the repository
- Make your changes
- Submit a Pull Request
- After your Pull Request is accepted it will be merged

Before you make your changes, check to see if an issue exists already for the change you want to make. If not create one. We'll use the issue to have a conversation about the new feature you want to add or the problem you want to fix.

The versioning of the library follows the [Semantic Versioning](https://semver.org/) Specification.