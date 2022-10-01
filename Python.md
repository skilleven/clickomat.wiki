# Run Clickomat from python-file

To run from python-script you need to have at least this construct:

```python
from clickomat import Clickomat
c = Clickomat('.','t1.txt',"images")
c.main()
```

* You have to specify the location of your clicklist with the first param. Here it is a dot because the python file is in the same directory as the Clickomat script txt-file (clicklist).
* Next is the name of the clicklist (text-file) to read instructions from `t1.txt`
* You CAN specify a folder for your target-images but those can also be located on txt-file level. Then you would write a dot here.

An working example of this constellation can be found in the [checkboxolympics testcase](https://github.com/skilleven/clickomat/tree/main/testcases/checkboxolympics).


## Parameters

You can change some default parameters:


```
c.confidence           = 0.95
c.autoswitch           = False
c.autoswitch_pause     = 1
c.logging              = True
c.step_pause           = 0.06
c.switch_pause         = 0
c.switch               = True
```
* `confidence` - how accurate the target detector works
* `autoswitch` - if True a TAB-switch is performed after script execution
* `autoswitch_pause` - pause before autoswitch in seconds
* `logging` - if True a detailed log of the activities is printed while execution
* `step_pause` - minimum pause between every step in seconds 
* `switch_pause` - pause after a normal switch command in seconds
* `switch` - if False no switches are performed at all

For Example you could write:

```python
from clickomat import Clickomat
c = Clickomat('.','t1.txt',"images")
c.confidence = 0.95
c.autoswitch = True
c.logging = False
c.main()
```