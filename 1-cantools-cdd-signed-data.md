Title: cdd: decode signed and floating point data
Repository: cantools/cantools, into master
Branch: fix/cdd-signed-data

---

A data type in a CDD file says how its raw value is encoded: `enc='uns'`, `'sgn'`, `'flt'` or `'dbl'`. The loader reads this attribute but doesn't use it, so all data is decoded as unsigned integers.

```python
import cantools

cdd = '''<CANDELA><ECUDOC>
  <DATATYPES>
    <IDENT id='t'><NAME><TUV>Temperature</TUV></NAME><CVALUETYPE bl='8' bo='21' enc='sgn'/></IDENT>
  </DATATYPES>
  <ECU><VAR><DIAGCLASS><DIAGINST>
    <QUAL>Sensor</QUAL><STATICVALUE v='1'/>
    <SIMPLECOMPCONT><DATAOBJ dtref='t'><QUAL>Temperature</QUAL></DATAOBJ></SIMPLECOMPCONT>
  </DIAGINST></DIAGCLASS></VAR></ECU>
</ECUDOC></CANDELA>'''
did = cantools.database.load_string(cdd, 'cdd').get_did_by_name('Sensor')
print(did.decode(b'\xfe'))
# before: {'Temperature': 254}
# now:    {'Temperature': -2}
```

Negative values could not be encoded, and texts for negative values were never found. `example-diddatarefs.cdd` has such types: `DTC_FaultDetectionCounter` has a text for -128.

The loader now marks `sgn` data as signed. `flt` and `dbl` data with 16, 32 or 64 bits becomes floating point data. All other encodings are still read as unsigned integers.

The new test encodes and decodes a DID with all of these types and fails without the change. The decoded DIDs of the example files don't change.

Assisted by Claude Code
