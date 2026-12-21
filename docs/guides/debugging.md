# Debugging

Crystal programs can be debugged with general purpose native debuggers such as [GDB](https://www.sourceware.org/gdb/) and [LLDB](https://lldb.llvm.org/), and with debuggers integrated in IDEs that use them.

## Debug information

By default, the compiler emits debug information (DWARF) for the compiled program, so a debugger can show source file names, line numbers and local variables. This is also what makes stack traces of unhandled exceptions point to `path/file.cr:line`.

The `--no-debug` flag of `crystal build` skips this information, which makes the binary smaller but much harder to debug (see [Build Docker Image](build_docker_image.md) and [`crystal build`](../man/crystal/README.md)). Build without it when you want to debug the program. The [`debug` compile-time flag](../syntax_and_semantics/compile_time_flags.md) is set when debug information is generated.

Optimizations can make a debug session confusing (variables optimized out, code executed in a different order than the source). When debugging, build without `--release`:

```console
$ crystal build src/my_app.cr -o my_app
```

## Starting a debug session

Start the compiled binary in the debugger:

```console
$ gdb ./my_app
```

```console
$ lldb ./my_app
```

Some commonly used commands (the first is GDB, the second LLDB):

| Action | GDB | LLDB |
| --- | --- | --- |
| Run the program | `run` | `run` |
| Set a breakpoint at a line | `break my_app.cr:12` | `breakpoint set --file my_app.cr --line 12` |
| Show the stack trace | `backtrace` | `thread backtrace` |
| Step to next line | `next` | `next` |
| Step into a call | `step` | `step` |
| Continue running | `continue` | `continue` |
| Print a variable | `print foo` | `print foo` |
| List local variables | `info locals` | `frame variable` |

## Breaking from the source code

The `debugger` macro invokes an execution trap, with the same effect as a breakpoint at that line:

```crystal
def compute(x)
  y = x * 2
  debugger # execution stops here when run under a debugger
  y + 1
end

compute(3)
```

If the program runs without a debugger attached, the process usually terminates (with an exit reason of `Process::ExitReason::Breakpoint`). Remove `debugger` calls before releasing your program.

In the Crystal interpreter (`crystal i`), `debugger` instead drops into the REPL's pry mode.