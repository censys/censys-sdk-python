# Kind

key_exchange: the groups were offered as the key exchange transform. hybrid_key_exchange: ML-KEM offered as an additional key exchange alongside a classical group (hybrid, RFC 9370). IKEv2 only.

## Example Usage

```python
from censys_platform.models import Kind

value = Kind.UNKNOWN

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                  | Value                 |
| --------------------- | --------------------- |
| `UNKNOWN`             |                       |
| `KEY_EXCHANGE`        | key_exchange          |
| `HYBRID_KEY_EXCHANGE` | hybrid_key_exchange   |