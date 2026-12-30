Title: Scale CAN and LIN signals that have a value table in get_can_signal
Repository: danielhrisca/asammdf, into development
Branch: fix/can-signal-scaling-with-value-table

---

`get_can_signal` and `get_lin_signal` return the raw bus values of a signal as soon as the database has a value table for it. Many databases have one on ordinary measured signals, for example `254 "Error" 255 "SNA"`.

```
BO_ 256 M: 8 ECU
 SG_ Temp : 0|8@1+ (0.5,-40) [0|0] "C" ECU
VAL_ 256 Temp 254 "Error" 255 "SNA" ;
```

For frames with the raw values 100, 120 and 255:

```python
mdf.get_can_signal("Temp", database="temp.dbc").samples
# development: [100 120 255]
# this PR:     [10.  20.  87.5]
```

There is no error or warning, and without the `VAL_` line the result was already right.

**Cause:** `ignore_value2text_conversion` is `True` by default. `apply_conversion` then skips the whole conversion if it contains texts, and with it the factor and the offset. Release 7.3.17 still applied them.

**Change:** `apply_conversion` now leaves out only the texts. The factor and offset, or the scale ranges of the signal, are applied to all samples. `raw=True`, `ignore_value2text_conversion=False` and `extract_bus_logging` give the same results as before, and signals with factor 1 and offset 0 keep their integer type.

**Tests:** one new test reads a signal with and without a value table through `get_can_signal`, the other one covers scale ranges. Both fail on `development`. I also compared a multiplexed message with seven signals (signed, unsigned, float, negative factor) with the values that cantools decodes, and they are equal. The tests that download the OBD2 and J1939 recordings could not run on my machine, because the download is blocked there; the other tests in `test_CAN_bus_logging.py` and `test_CAN_pdu_extraction.py` pass.

Assisted by Claude Code
