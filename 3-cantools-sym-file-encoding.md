Title: database: read SYM files as cp1252 in add_sym_file()
Repository: cantools/cantools, into master
Branch: fix/sym-file-encoding

---

`load_file()` and `dump_file()` use cp1252 for SYM files, but the default encoding of `Database.add_sym_file()` is utf-8. Characters like `°` or `µ` in units and comments are lost without an error, because the files are opened with `errors='replace'`:

```python
import cantools

filename = 'tests/files/sym/special-chars-6.0.sym'
db = cantools.database.Database()
db.add_sym_file(filename)
print(db.as_sym_string() == cantools.database.load_file(filename).as_sym_string())  # False
```

The default is now cp1252, as in `load_file()` and `add_dbc_file()`. Programs that read SYM files in utf-8 need to pass `encoding='utf-8'`, which `load_file()` already requires.

The new test compares both ways to load the file above.

Assisted by Claude Code
