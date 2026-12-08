# Result

accepted: the responder chose an offered group. refused: the responder answered but chose none. no_reply: the responder did not reply. error: the set was not resolved, because of an unusable or unexpected reply or because the packet cap or the scan deadline was reached first; for IKEv2 ML-KEM as the key exchange, also when the responder chose a classical group although ML-KEM was offered first.

## Example Usage

```python
from censys_platform.models import Result

value = Result.UNKNOWN

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `UNKNOWN`  |            |
| `ACCEPTED` | accepted   |
| `REFUSED`  | refused    |
| `NO_REPLY` | no_reply   |
| `ERROR`    | error      |