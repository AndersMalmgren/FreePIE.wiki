```python

def EnsureMapRange(val, IB, IE, OB, OE): # a recreation of GPIE's EnsureMapRange; parameters are Value, Input Begin, Input End, Output Begin and Output End
	return max(min(((val - IB) / (IE - IB)) * (OE - OB) + OB, OE), OB)

```