Title: cdd: apply the divisor of linear conversions
Repository: cantools/cantools, into master
Branch: fix/cdd-comp-divisor

---

The linear conversions in CDD files can have a divisor next to the factor and the offset. The loader ignores it, so the values are too large. This happens in `tests/files/cdd/example.cdd`, where the `SawTooth` DID has these conversions:

```xml
<COMP f='1' div='255' o='0'>    <!-- Norm8bit -->
<COMP f='20' div='255' o='0'>   <!-- sinus_period, in seconds -->
```

```python
import cantools

db = cantools.database.load_file('tests/files/cdd/example.cdd')
print(db.get_did_by_name('SawTooth').decode(b'\xff\xff\xff'))
# before: {'ampl': 255, 'period': 5100, 'value': 255}
# now:    {'ampl': 1.0, 'period': 20.0, 'value': 1.0}
```

The physical value is now `raw * f / div + o`. The CDD parser of LevyHe/PyUds uses the same formula. A divisor of 0 raises a `ParseError`, like other invalid values.

The existing tests expected the values without the divisor for `SawTooth` and `Sine`, so I changed them. The raw bytes in these tests stay the same. The new test also covers an offset and invalid divisors.

Assisted by Claude Code
