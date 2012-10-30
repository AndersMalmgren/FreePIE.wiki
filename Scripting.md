**Note: FreePIE 0.4.211.0 and later uses Python syntax**

This wiki page is dedicated to help you get started with scripting in FreePIE.
If you need help with the Python syntax please look at the Python syntax reference manual found here

http://docs.python.org/2/reference/

Plugin event can be declared like this
```python
def update():
    #Do stuff
if starting:
    freeTrack.update += update
```
Some plugin uses enums
```python
keyboard.getPressed(Key.LeftShift)
```