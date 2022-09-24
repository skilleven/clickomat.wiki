Any ideas are very welcome. Do not hesitate to contact me.


## switch

The class should be able to receive the parameter switch=0.
So if c.py switch=0 is run, all switch commands in the script are ignored.
This prepares the command lookup...

---

## lookup

Defines if a new python script is called at any step. So you would place this command at the beginning and if a target is found during runtime, the script ends and calls another one.
```
lookup -image c.py
```
This example would stop the execution of the current script and starts itself from the beginning.
Of course any other python file can be given as parameter here.

---

## methods

Move all commands into methods. At presend the class is pretty mixed. Some commands are processed via methods, others are located directly in the loop.

---

## Stream Deck

Figure out how scripts could be started althoug they are in a virtual environment. Currently scripts can only be started by Stream Deck when all dependencies are installed on system level...