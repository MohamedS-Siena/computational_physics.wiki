# Overview
Lab 1 of comp phys.

# Examples

```python
def req(r1,r2,r3):
  '''
  returns total resistance of a three-resistor parallel circuit
  '''
  resistance = 1/(1/r1+1/r2+1/r3)
  return resistance
```