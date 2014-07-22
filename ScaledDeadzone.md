Requires [EnsureMapRange](https://github.com/AndersMalmgren/FreePIE/wiki/EnsureMapRange) and [Sign](https://github.com/AndersMalmgren/FreePIE/wiki/Sign)


```python

def ScaledDeadzone(val, mini, maxi, dz): #Paremeters are Value, Minimum, Maximum and Deadzone Size.
	scaled = EnsureMapRange(val,mini,maxi, -1.0,1.0)
	
	output = 0.0
	
	if abs(scaled) > dz:
		output = EnsureMapRange(abs(scaled), dz, 1.0, 0.0, 1.0) * sign(val)
	
	return EnsureMapRange(output,-1.0,1.0, mini,maxi)

```