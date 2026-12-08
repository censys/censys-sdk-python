# TLSGroupProbeResult

accepted: the server chose an offered group. refused: the server answered but chose none. closed: the server closed the connection without a TLS reply. error: no usable answer (connect failure, timeout, unparseable reply).

## Example Usage

```python
from censys_platform.models import TLSGroupProbeResult

value = TLSGroupProbeResult.UNKNOWN

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `UNKNOWN`  |            |
| `ACCEPTED` | accepted   |
| `REFUSED`  | refused    |
| `ERROR`    | error      |
| `CLOSED`   | closed     |