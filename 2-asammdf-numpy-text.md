Title: Keep the full text of numpy string arrays
Repository: danielhrisca/asammdf, into development
Branch: fix/numpy-text-samples

---

A `Signal` with a numpy string array loses everything after the first character when it is appended to an MDF 4 file:

```python
import numpy as np
from asammdf import MDF, Signal

mdf = MDF()
mdf.append([Signal(np.array(["ready", "running", "off"]), np.arange(3.0), name="state")])
print(mdf.get("state").samples)
# development: [b'r' b'r' b'o']
# this PR:     [b'ready' b'running' b'off']
```

There is no error, so the text is lost once the file is saved. The same values as a Python list are stored correctly.

**Cause:** `Signal` encodes text only if the samples are not a numpy array yet. The array keeps numpy's own format with 4 bytes per character, and the text ends at the first zero byte when it is read.

**Change:**

- `Signal` encodes numpy string arrays in the same way as lists. This also covers object arrays that hold only `str`, which raised `Unknown type: dtype=object`.
- `MDF.extend` encodes string arrays with the encoding of the channel; it had the same problem.
- If the text does not fit the given encoding, for example Japanese text with `latin-1`, the samples were already written as UTF-8. The signal now says so too, instead of keeping the wrong encoding.

`Signal.samples` holds bytes for such arrays now, as it already did for lists.

**Tests:** the new tests append and extend string and object arrays in all four encodings, with and without `compact_vlsd`. `test_mdf4.py`, `test_mdf23.py`, `test_signal.py` and `test_mdf.py` give the same results as on `development`; `test_partial_read_of_vlsd_channel_reads_signal_data_in_parts` fails on my machine with and without this change. I ran `test_mdf.py` without its demo files, because the download is blocked there.

Assisted by Claude Code
