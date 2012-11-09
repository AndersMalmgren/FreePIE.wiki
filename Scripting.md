**Note: FreePIE 0.4.211.0 and later uses Python syntax**

This wiki page is dedicated to help you get started with scripting in FreePIE.
If you need help with the Python syntax please look at the Python syntax reference manual found here

http://docs.python.org/2/reference/

Please see the [script examples](
http://andersmalmgren.github.com/FreePIE/samples.html) for ideas.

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
FreePIE includes all standard Python libs so you can use them from script, the code completion database does not contain these libraries, the plan is to support these in a later version of FreePIE. 
http://docs.python.org/2/library/index.html

Math lib example: http://docs.python.org/2/library/math.html
```python
yaw = math.degrees(freeTrack.yaw)
```
**Python pitfalls**
* Global variable  scoping in python needs to be explicit declared, so if you use a global variable form a event delegate use the global keyword like this
```python
def update():
    global yaw
    yaw = freeTrack.yaw

if starting:
    yaw = 0
    freeTrack.update += update
```