Title: list: add the --encoding option
Repository: cantools/cantools, into master
Branch: fix/list-encoding

---

`cantools list` is the only subcommand that loads a database file and has no `--encoding` option. For a DBC file in utf-8 it prints units like `Â°C`, and there is no way to change that on the command line.

This adds `-e`/`--encoding` as in `dump`, `convert`, `decode`, `monitor`, `plot` and `generate_c_source`. The default stays the same.

The new test lists a DBC file in utf-8 with and without the option.

Assisted by Claude Code
