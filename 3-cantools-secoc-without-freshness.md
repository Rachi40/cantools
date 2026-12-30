Title: secoc: support messages without a freshness value
Repository: cantools/cantools, into master
Branch: fix/secoc-without-freshness

---

Secured messages don't have to use a freshness value. AUTOSAR SecOC has a profile for this, `24Bit-CMAC-No-FV`, and #444 mentions ARXML files with a `FRESHNESS-VALUE-LENGTH` of 0. Such files load, but the authenticator cannot be computed, applied or verified:

```python
import cantools.autosar

with open('tests/files/arxml/system-4.2.arxml') as fin:
    arxml = fin.read()
arxml = arxml.replace('<FRESHNESS-VALUE-LENGTH>32<', '<FRESHNESS-VALUE-LENGTH>0<')
arxml = arxml.replace('<FRESHNESS-VALUE-TX-LENGTH>6<', '<FRESHNESS-VALUE-TX-LENGTH>0<')
message = cantools.database.load_string(arxml, 'arxml').get_message_by_name('Message3')
print(cantools.autosar.apply_authenticator(bytes(6), message, lambda *args: b'\xff\xff', 0))
# before: bitstruct.Error: bad format 'u16r32u0'
# now:    bytearray(b'\x00\x00\x00\x00\xff\xc0')
```

It's the same if `FRESHNESS-VALUE-LENGTH` is missing, with the format `u16r32uNone`.

`compute_authenticator()` now leaves the freshness value out of the authenticated data if its length is 0 or missing. The authenticated data is then the data ID and the payload. Nothing changes for messages with a freshness value.

#934 fixed the related case where a freshness value exists but isn't transmitted.

The new test covers a length of 0 and a missing length, and fails without the change.

Assisted by Claude Code
