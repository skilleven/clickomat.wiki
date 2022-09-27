# Clickomat Documentation

Clickomat is a Python-Script for automating click sequences, text entries and more.

The purpose of Clickomat is to map the sometimes relatively long python commands from pyautogui by Al Sweigart with short,
single-line commands that are processed in a simple text list.

Originally intended for software testing, there are of course numerous other use cases. For example, an interesting use case is to replace the Stream Deck's very limited click automation.

---

## Commands

### switch
The switch command executes the key combination Alt-Tab (Windows) or Command-Tab (Mac) and thus switches between the terminal and the target application. To do this, the target application must be accessible in the next tab step.

The class is able to receive the parameter `switch=False`

So you can set switch in c.py by 
```
c.switch = False
```
`from v0.1.4`

If `switch` is False all switch commands in the script are ignored. This is important with the use of the command `lookup`...



---

### click
Performs a click where the mouse cursor is currently located.

```
click
```

Additional parameters can be passed here. The exclamation mark (!) stands for a forced click. This means that the script will be aborted if the click target could not be found.

The forced click only makes sense if at least one image (screenshot snippet) is passed as a parameter.

The image parameter is passed with a hyphen followed by the image name without spaces. Images have to be in png format.

```
click -image
```
In this case, the target image is image.png

Several destinations can be transferred, the one that Clickomat finds first on the screen is then clicked. This actually only makes sense if you can assume that either one or the other target is on the screen.

The targets are separated by slashes (/). Always without spaces. Spaces are also always an important part of the syntax.

```
click -image1/image2/image3 ...
```

The images are not clicked one after the other, but only one per command line.

```
click ! -image1/image2/image3 ...
```
This line means that at least one of the images has to be clicked or the script will be terminated.

---

### doubleclick

Exactly the same behavior and parameters as click, only with double click.

---

### pos

The mouse is centered over the specified screenshot snippet.

Theoretically, multiple images can be transferred here also - the search behavior is always the same: the first one found is used.

```
click -image
click -image1/image2/image3 ...
```
---

### drag

A click-drag is performed on the given image target, from top left to bottom right.

```
drag -image
```

the command can be modified to drag from bottom left to top right. Only one target can be specified.

```
drag up -image
```

---

### await

Script execution is paused until one of the specified targets is found. Default search timeout is 10 seconds. If the target is not found within the timeout, the script aborts. The timeout can be changed by parameter.

```
await -image
await -image1/image2/image3 ...
```
The timeout can be changed by parameter (5 seconds):

```
await 5 -image
await 5 -image1/image2/image3 ...
```

---

...


---

### lookup

-> chaining function

You can at any time set a target to lookout for the entire (left) runtime. If the target is found the given python script is executed. The initial script is aborded.

This Command will slow down the execution. Don't use if speed matters ...

In other words: \
lookup defines if a new python script is called at any step. So you would place this command at the beginning and if a target is found during runtime, the script ends and calls another one.
```
lookup -image c.py
```
This example would stop the execution of the current script and starts itself from the beginning.
Of course any other python file can be given as parameter here.


---


to be continued...