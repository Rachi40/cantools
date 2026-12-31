Title: plot: skip remote frames
Repository: cantools/cantools, into master
Branch: fix/plot-remote-frames

---

A remote frame asks for a message and carries no signal values. `cantools decode` and `cantools monitor` skip these frames, but `cantools plot` tries to decode the empty payload and prints an error for each one:

```
$ echo "(1609395083.451020) vcan0 00000343#R" | cantools plot -o plot.png tests/files/dbc/abs.dbc
Failed to parse data of frame id 835 (0x343): Wrong data size: 0 instead of 8 bytes
```

With `--show-invalid-data` or `--show-errors` they also appear as invalid data in the plot.

`plot` now skips them as well. The existing tests expected the error "like in 'cantools decode'". `decode` hasn't reported remote frames since 90a4551d, so I updated these tests. A data frame that is too short is still reported.

I added a test for remote frames of known and unknown messages.

Assisted by Claude Code
