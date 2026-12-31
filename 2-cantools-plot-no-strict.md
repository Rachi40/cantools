Title: plot: plot truncated messages with --no-strict
Repository: cantools/cantools, into master
Branch: fix/plot-no-strict

---

With `--no-strict`, `cantools decode` decodes the signals that are contained in a truncated message. `cantools plot --no-strict` still rejects the whole message:

```
$ echo "vcan0 00000343 [4] 65 04 57 04" | cantools plot --no-strict -o plot.png tests/files/dbc/abs.dbc
Failed to parse data of frame id 835 (0x343): Wrong data size: 4 instead of 8 bytes
```

So a log that `decode` can read gives an empty plot. `plot` now passes `allow_truncated` to `decode_simple()` in this case, and the first two wheel speeds of the message above are plotted. Nothing changes without `--no-strict`.

The new test checks a truncated message with and without the option.

Assisted by Claude Code
