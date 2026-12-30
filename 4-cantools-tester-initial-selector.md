Title: tester: ignore initial values which select no signals
Repository: cantools/cantools, into master
Branch: fix/tester-invalid-initial-selector

---

`Tester` cannot be created if a multiplexer has an initial value which is not one of its multiplexer ids. DBC files often have a start value of 0, while the multiplexer ids start at 1. One such message is enough, even if the test never uses it:

```python
import can
import cantools.tester

db = cantools.database.load_string('''VERSION ""
BU_: Node
BO_ 100 Msg: 8 Node
 SG_ Mux M : 0|8@1+ (1,0) [0|255] "" Node
 SG_ A m1 : 8|8@1+ (1,0) [0|255] "" Node
 SG_ B m2 : 8|8@1+ (1,0) [0|255] "" Node

BA_DEF_ SG_ "GenSigStartValue" INT 0 255;
BA_DEF_DEF_ "GenSigStartValue" 0;
BA_ "GenSigStartValue" SG_ 100 Mux 0;
''', 'dbc')
bus = can.Bus(interface="virtual")
tester = cantools.tester.Tester("", db, bus)
print(tester.messages['Msg'])
bus.shutdown()
# before: EncodeError: A valid value for the multiplexer selector signal "Mux" is required:
#         Expected one of {1 or 2}, but got 0
# now:    {'Mux': 1, 'A': 0, 'B': 0}
```

`tests/files/dbc/multiplex_2.dbc` has the same problem with the multiplexer `S11`.

If the initial value is not a valid multiplexer id, the tester now logs a warning and uses the id that it uses for multiplexers without an initial value, or the lowest valid one if that id is outside of the minimum and maximum of the signal. Valid initial values are used as before, also if the id has no signals and only exists as a choice of the multiplexer.

The new tests cover valid and invalid initial values, with and without scaling, ids without any signals, ids below the minimum, the warning, and the file above. I also compared the initial data of all messages in the test files. Only the messages that couldn't be encoded before are different.

Assisted by Claude Code
