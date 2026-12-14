<img src="https://raw.githubusercontent.com/Hyper-Kepler-Language/hkl/main/icon/hkl.svg" alt="hkl" width="96">

# hkl-stdlib

The standard library of [hkl](https://github.com/Hyper-Kepler-Language/hkl): one file
for each module, `std::list` in `list.hkl`, and `builtin.hkl`, the runtime that every
program has without an import.

In hkl it is the submodule `std/`. The compiler carries these files inside itself and
compiles the modules a program imports along with the program. To try a change
without building the compiler anew, point it at a checkout:

```
HKL_STD=/path/to/hkl-stdlib hklc run program.hkl
```

What the library holds, and the rules it keeps, are in `SPEC.md` of hkl.
