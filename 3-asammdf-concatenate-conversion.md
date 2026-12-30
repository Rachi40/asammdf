Title: Raise in concatenate when a later file changes a conversion
Repository: danielhrisca/asammdf, into development
Branch: fix/concatenate-changed-conversion

---

`MDF.concatenate` joins the raw values of all files and keeps only the conversions of the first one. If a later recording scales a channel differently, for example after a software update of the ECU, its values come out wrong without any message:

```python
import numpy as np
from asammdf import MDF, Signal

def recording(factor):
    mdf = MDF()
    conversion = {"a": factor, "b": 0.0}
    mdf.append([Signal(np.array([10, 20], dtype="u1"), np.arange(2.0), name="speed", conversion=conversion)])
    return mdf

print(MDF.concatenate([recording(0.5), recording(0.1)]).get("speed").samples)
# development: [ 5. 10.  5. 10.]
# expected:    [ 5. 10.  1.  2.]
```

A value table with other texts has the same effect: "off" can become "on".

**Change:** `concatenate` now raises an `MdfException` that names the file and the channel and points to `MDF.stack`, which keeps the conversions of all files. #1392 did the same for channels that are stored as another number type.

Files that could be joined correctly still can. If the conversions differ, the samples of the later file are converted with both, and only a different result raises. So these are still accepted:

- another formula or name for the same scaling
- factors that differ only in the last digits
- a value table with additional texts that the recording doesn't use
- differences that only affect samples marked as invalid

Channels in another order are compared by name.

**Tests:** the new tests cover ten pairs of conversions and files with another channel order. `test_mdf4.py`, `test_mdf23.py`, `test_signal.py`, `test_select.py` and `test_mdf.py` give the same results as on `development`; `test_partial_read_of_vlsd_channel_reads_signal_data_in_parts` fails on my machine with and without this change. I ran `test_mdf.py` without its demo files, because the download is blocked there.

Assisted by Claude Code
