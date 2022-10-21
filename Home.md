# Clickomat Documentation

Clickomat is a Python-Script for automating click sequences, text entries and more.

The purpose of Clickomat is to map the sometimes relatively long python commands from pyautogui by Al Sweigart with short, single-line commands that are processed in a simple text list.

Originally intended for software (GUI) testing, there are of course numerous other use cases. For example, replacing Stream Deck's very limited click automation.

---

## Terminology
* **Clicklist:** the txt-file which holds your command-list
* **Target:** screenshot-snippet image (.png) which defines a screen area to click on or to wait for

---

## Sections

Clicklists can be divided into sections. Each section can be run individually. The 1st section will be run first, after that you can jump between different sections. Jumps can be linked to conditions (if a specific target is found) or can be executed directly.

Begin a section with a line like this:
```
##SECTIONNAME
```
SECTIONNAME can be everything consisting of `a-z` `A-Z` `0-9`. The use of `-` and `_` is also allowed. Convention is capital letters without separators.

You can jump to sections with `lookup`, `if` or `go`.

---

## Commands

### switch
shorthand: `>`

The switch command executes the key combination `Alt`-`Tab` (Windows) or `Command`-`Tab` (Mac) and thus switches between the terminal and the target application. To do this, the target application must be accessible in the next tab step.


> The class is able to receive the parameter `switch=False`
> So you can set switch in c.py by
> ```
> c.switch = False
> ```
> If `switch` is False all switch commands in the script are ignored.


---

### click
shorthand: `c`

Performs a click where the mouse cursor is currently located.

```
click

c
```

Additional parameters can be passed here. The exclamation mark `!` stands for a forced click. This means that the script will be aborted if the click target could not be found.

The forced click only makes sense if at least one target is passed as a parameter.

The target parameter is passed with a hyphen followed by the image name without spaces. Images have to be in png format.

```
click -image

c -image
```
In this case, the target image is 'image.png'

Several targets can be set, the one that Clickomat finds first on the screen is clicked. This actually only makes sense if you insist that either one or the other target is on the screen.

The targets are separated by slashes `/`. Always without spaces. Spaces are also always an important part of the syntax.

```
click -image1/image2/image3 ...

c -image1/image2/image3 ...
```

The targets are not clicked one after the other, but only one per command line.

```
click ! -image1/image2/image3 ...

c ! -image1/image2/image3 ...
```
This line means that at least one of the targets has to be clicked or the clicklist will be terminated.


---

### doubleclick
shorthand: `dc`

Exactly the same behavior and parameters as click, only with double-click.

---

### rightclick
shorthand: `rc`

Exactly the same behavior and parameters as click, only with right-click.

---

### shiftclick
shorthand: `sc`

Exactly the same behavior and parameters as click, but with `SHIFT` held.

---

### screenshot
shorthand: `shot`

Makes a screenshot (timestamped file) and saves into `screenshots` directory.
You will be able to specify the name and location for the screenshots in a later version.


---

### mdown
shorthand: `md`

Left mouse-button down - Stays down until released by `mup`

---

### mup
shorthand: `mu`

Left mouse-button up

---

### pos

The mouse is centered over the specified target.

Theoretically, multiple images can be transferred here also - the search behavior is always the same: the first one found is used.

```
click -image
click -image1/image2/image3 ...
```

---

### posX
shorthand: `x` or `X`

Move mouses X-coordinate to value in pixel from **left**.

```
posX 300

X 300
```
This leaves the Y-coordinate as is but sets X-coordinate to 300px.

> Clickomat has a tool for finding the right coordinates.
> Run it in "Position Detection" mode by typing:
> ```
> clickomat -pos
> ```
> The current mouse coordinates will be shown in the terminal.
> Any keypress ends the detector and copys the clickscript commands
> into the clipboard. (v1.0.0 or higher)


---

### posY
shorthand: `y` or `Y`

Move mouses X-coordinate to value in pixel from **top**.

```
posY 300

Y 300
```
This leaves the X-coordinate as is but sets Y-coordinate to 300px.


---

### right / left / up / down
shorthand: `r` / `l` / `u` / `d` )

Moves the mouse pointer x pixels in the specified direction.
```
right 20
up 20

r 20
u 20
```
Moves the mouse 20 pixels right and 20 up.

---


### drag

A click-drag is performed on the given target, from top left to bottom right.

```
drag -image
```

the command can be modified to drag from bottom left to top right. Only one target can be specified.

```
drag up -image
```
Drag is also able to take a duration time. So if the drag should take 2.5 seconds for example you would write (v1.0 or higher):

```
drag 0.5 -image
drag up 0.5 -image
```

---

### await
shorthand: `a`

Script execution is paused until one of the specified targets is found. Default search timeout is 10 seconds. If the target is not found within the timeout, the script aborts. The timeout can be changed by parameter.

```
await -image
await -image1/image2/image3 ...

a -image
a -image1/image2/image3 ...
```
The timeout can be changed by parameter (5 seconds):

```
await 5 -image
await 5 -image1/image2/image3 ...
```

---

### write
shorthand: `w`

Types text into the currently selected text-area of any sort.

```
write "C:\projects\Bug-Test.txt"

w "C:\projects\Bug-Test.txt"
```
Example writes out a path.


---

### pop

Pops up a message and waits for button click. (v0.3.3)

```
pop "Please click the Button"
```

---


### enter
shorthand: `.`

Presses `ENTER`

---


### scroll
shorthand: `sc`

Triggers scroll wheel event. You have to specify how much scroll units to perform. \
Depending on the scrolling settings of the OS you can scroll up/down by giving positive or negative values.
```
scroll 20
scroll -20

sc 20
sc -20
```

---

### stop
Aborts the script.

---

### del
shorthand: `d`

You can specify a file to delete.
```
del "C:\projects\Bug-Test.txt"

d "C:\projects\Bug-Test.txt"
```
Deletes the file at the given path.

---

### del dir
shorthand: `dd`

Same as del but for entire directory.

---

### Pauses
By simply putting a number you can set a pause for `x` seconds.

```
2
5.5
```
The scripts pauses for 2 seconds and then 5.5 seconds more. Floats allowed.

---

### Comments
You can place comments and blank lines wherever you like.
```
# This is a normal comment
#click
# click
```
Comments can be marked by a # followed by space or the # can be part of the command.

---

### lookup
shorthand: `lu`

You can at any time set a target (multiple with v0.3.3) to lookout for the entire (left) runtime of a section. If the target is found, the given SECTION is executed. The calling section is aborted.

```
lookup -image ->SECTION2

lu -image ->SECTION2
```
This example would stop the execution of SECTION1 and start SECTION2 if `image.png` is found during the rest of SECTION1.
The parameter has to be marked with an arrow `->` .

Similar functions are planned for 0.3.3:
**blacklist:** Define target(s) which abort complete script immediately if found.
**whitelist:** Define target(s) which HAVE TO BE visible on screen. If not, script is also aborted immediately.
---


### if

If the target is found, the given SECTION is executed. The calling section is aborted if `image.png` is found directly.
The parameter has to be marked with an arrow `->` .

Multiple targets possible.

```
if -image ->SECTION2
```
This example would stop the execution of SECTION1 and start SECTION2.
The parameter has to be marked with an arrow `->` .


---


### go

-> chaining function

The running section is aborted, new section started.

```
go ->SECTION1
```
This example would stop the execution of SECTION1 and start SECTION2 without any condition.
The parameter has to be marked with an arrow `->` .


---

### end

You CAN pop a message when the clicklist is finished - optional \
Don't confuse with `stop` !
```
end
```
Does NOT stop the clicklist. It just pops up a message!

