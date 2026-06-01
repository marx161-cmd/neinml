# NEINML (a.k.a. 9ML)

**Visible‑indent YAML variant — because YAML? NEIN.** 🇩🇪

YAML uses indentation with spaces to convey structure.  As anyone who has
been bitten by a misplaced tab can attest, those invisible characters
quickly become a source of frustration.  **NEINML** makes the structure
explicit: each indented line begins with a visible number describing
how far to indent that line.

This tiny repository contains a simple converter, examples and a
license so you can play with the idea and decide whether you want to
build on it.

## Example

NEINML input (the number of spaces to indent comes from the digit on
each line):

```neinml
Thing:
2OtherThing:
4Name: Hans
4Age: 42
2Items:
4- bread
4- water
```

Converted to YAML (using a two‑space indent):

```yaml
Thing:
  OtherThing:
    Name: Hans
    Age: 42
  Items:
    - bread
    - water
```

NEINML is also flexible enough to express *levels* rather than
literal spaces.  With the `--levels` flag each number represents an
indentation *level* (multiplied by a configurable tabstop).

```neinml
Thing:
1OtherThing:
2Name: Hans
2Age: 42
1Items:
2- bread
2- water
```

Running with `--levels --tabstop 4` will turn that into YAML using
4‑space indentation per level.

## Why NEINML?

- **Human‑readable:** you can see the structure without counting
  invisible spaces or worrying about mixed tabs.
- **Editor‑proof:** tabs versus spaces cannot silently corrupt your
  indentation, because the indentation is encoded in the text itself.
- **Pipeable:** a tiny preprocessor can convert NEINML to YAML and
  back, which means you can continue to use existing YAML tooling in
  your pipeline.

## Usage

This repository provides a small Python script, `neinml2yaml`, that
converts NEINML to YAML and vice versa.  It accepts one or more
filenames as arguments or reads from standard input if none are given.

### Convert NEINML → YAML

```bash
neinml2yaml input.neinml > output.yaml
```

By default, the digit at the start of each line indicates the number
of spaces to indent that line.  Comments and blank lines are passed
through unchanged.

### Level‑based indentation

If you prefer to think in terms of *levels* instead of raw spaces,
add the `--levels` flag.  In this mode each digit represents a
nesting level, multiplied by the `tabstop` (2 spaces by default).

```bash
neinml2yaml --levels --tabstop 4 input.neinml > output.yaml
```

### Reverse conversion (YAML → NEINML)

You can also convert regular YAML back into NEINML.  This simply
replaces leading spaces with their count.  Use `--reverse` to
activate this mode:

```bash
neinml2yaml --reverse input.yaml > output.neinml
```

### Installation

To try the converter without installing, run it directly with
Python 3:

```bash
python3 neinml2yaml input.neinml > output.yaml
```

If you have [pipx](https://pypa.github.io/pipx/) or pip, you can
install it from this repository:

```bash
pipx install git+https://github.com/your‑username/neinml.git

# or with pip
pip install git+https://github.com/your‑username/neinml.git
```

After installation a `neinml2yaml` command will be available on your
`PATH`.

## Contributing

This idea is intentionally lightweight and public domain.  If you
build something interesting on top of it or improve the converter,
feel free to open issues or pull requests—or simply fork it and use
as you like.

## License

This work is dedicated to the public domain under the CC0 1.0
Universal license.  See the [LICENSE](LICENSE) file for the
full legal text.