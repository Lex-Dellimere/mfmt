# mfmt

mfmt formats [Mettle](https://github.com/The-Mettle-Project/Mettle) source.
It changes whitespace only and keeps your line breaks. It is written in
Mettle.

A program built with `--no-crash-report` is the same byte for byte before
and after formatting. The crash report a build includes by default records the
line each function starts on, so those numbers change when formatting moves
a function to another line.

## Install

You need the Mettle compiler and
[mbuild](https://github.com/Lex-Dellimere/mbuild).

```bash
git clone https://github.com/Lex-Dellimere/mfmt.git
cd mfmt
mbuild build
cp build/linux/debug/mfmt ~/.local/bin/
```

## Use

```bash
mfmt src            # format every .mettle file under src
mfmt --check src    # list the files that would change, exit 1 if any
mfmt --stdin        # read stdin, write the result to stdout
```

Before:

```mettle
fn scale(p:Point*,k:int32)->int32 {
      p->x=p->x*k;
      if(k>0)
      return -p->x+(int32)k
      else {
            return 0;
      }
}
```

After:

```mettle
fn scale(p: Point*, k: int32) -> int32 {
  p->x = p->x * k;
  if (k > 0)
    return -p->x + (int32)k
  else {
    return 0;
  }
}
```

mfmt has one style and no options. [docs/format.md](docs/format.md) has the
rules. A file with an unterminated string or comment is left alone, and so
are the lines between `// mfmt off` and `// mfmt on`.

In an editor, [mlsp](https://github.com/Lex-Dellimere/mlsp) formats through
the same code.

## Test

```bash
mbuild test
```

`fmt` checks 66 pairs of input and expected output under `tests/fmt`. `lex`
checks that the lexer loses no byte of the files under `tests`.

Over 2082 files of the Mettle tree, formatting leaves the compiler's AST
unchanged and a second run changes nothing.

## Windows

`mbuild build -t windows` builds `mfmt.exe`. It needs a Windows `mettle.exe`
built from the current Mettle source, named in `MBUILD_METTLE_WINDOWS`.
Under wine, `mfmt.exe` passes the formatter checks. It has not been run
on a Windows machine.

## What doesn't work yet

Do not build with `mbuild build -r` on the current compiler. Its release
mode check runs the program's file functions on made up inputs, which
leaves stray files in the folder, and then the optimizer crashes. The debug
build is the one to use.

## License

Apache 2.0. See [LICENSE](LICENSE).
