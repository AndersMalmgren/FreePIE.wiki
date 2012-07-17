This wiki page is dedicated to help you get started with scripting in FreePIE.
If you need help with the LUA syntax please look at the LUA syntax reference manual found here

http://www.lua.org/manual/5.1/manual.html

Not found in the link above is the syntax for listening to events
```lua
freeTrack.Update:Add(function() 
    --Do stuff
end)
```
And using Enums
```lua
keyboard:getPressed(Key.LeftShift)
```
Until we have code completion you have to check here for the objects and their public members.
Lets start with the helper objects **Code completion is now implemented, we wont update below with new plugins**

**diagnostics** Used to write debugging info to the console

Public members

* **debug** ( object arg ) : void

Writes a objects ToString() to the console
* **watch** ( object value ) : void

Writes a objects ToString() to a watch window in GUI

**filters** Used to filter and change the characteristics of a given signal

Public members
* **simple** ( double x, double smoothing ) : double

x is the input signal and smoothing is a value between 0.1 and 0.9, returns an output signal filtered on smoothing, bigger value on smoothing will result in more input lag
* **delta** ( double x ) : double

Returns the delta between two subsequent calls to this method

**Curves** Note that curves are accessed through the name you have given them in the settings part of FreePIE, so if you named a curve **yawCurve** you will access it from script with the name **yawCurve**

Public members
* **getY** ( double x ) : double

Returns the y value for the curve

**freeTrack** Used to access or emulate FreeTrack

Public methods
* **getYaw** () : float
* **getRoll** () : float
* **getPitch** () : float
* **getX** () : float
* **getY** () : float
* **getZ** () : float
* **setYaw** ( double yaw ) : void
* **setRoll** ( double roll ) : void
* **setPitch** ( double pitch ) : void
* **setX** ( double x ) : void
* **setY** ( double y) : void
* **setZ** ( double z) : void
* **Update** «event»

**ahrsImu** Used to access hardware with AHRS firmware loaded

Public methods
* **getYaw** () : float
* **getRoll** () : float
* **getPitch** () : float
* **Update** «event»