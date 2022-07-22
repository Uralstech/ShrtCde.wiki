# UI.py
***Module for GUI-making with [Tkinter](https://docs.python.org/3/library/tkinter.html)***

## **mkRoot()**
***Creates a Tkinter window and returns the Tk / Toplevel object***
___
**Parameters**

- `title`: (string) Title for the window.
- `size`: (string) Size of the window (widthxheight).
- `image`: (string) Path to image icon for the window (PNG).
- `mktoplevel`: (Tk window) If not None, function will return a Toplevel window; Otherwise a Tk window.

**KWARGS**

- `minsize`: (string) Minimum size for the window (widthxheight)
- `maxsize`: (string) Maximum size for the window (widthxheight)
- `resizable`: (string) Resize settings for the window.
  - `'x'`: (string) Makes X axis of the window non-resizable.
  - `'y'`: (string) Makes Y axis of the window non-resizable.
  - `'xy'`: (string) Makes both X and Y axis of the window non-resizable.
- `bg`: (string) Background color of the window.
___

## **mkFont()**
***Creates and returns a Tkinter font object***
___
**Parameters**

- `family`: (string) Font family for the font object.
- `size`: (integer) Size for the font object.
- `weight`: (string) Weight setting for the font object.
  - `'normal'`: (string) Normal weight setting for the font object.
  - `'bold'`: (string) Bold weight setting for the font object.
- `slant`: (string) Slant setting for the font object.
  - `'roman'`: (string) Normal slant setting for the font object.
  - `'italic'`: (string) Italic slant setting for the font object.
- `underline`: (integer) Underline setting for the font object.
  - `0`: (integer) Removes underline setting for the font object.
  - `1`: (integer) Adds underline setting for the font object.
- `overstrike`: (integer) Overstrike setting for the font object.
  - `0`: (integer) Removes overstrike setting for the font object.
  - `1`: (integer) Adds overstrike setting for the font object.
___

## **mkMenu()**
***Creates a menu for the Tkinter window. Returns the menu and a list of sub-menus, if any***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to which the menu will be attached.
- `command`: (dictionary) Dictionary with Name-Command pairs for the menu.
  - Example:
    - `{"foo" : bar}`
      - Creates item 'foo' which calls 'bar', a predefined function.
    - `{"cascade" : {"foo" : bar}}`
      - Creates a cacade menu called 'cascade' with item 'foo' which calls 'bar'.
    - `{"cascade" : {"foo" : bar, 0:0, "quit" : bar}}`
      - Creates seperator at '0:0' item in 'cascade'.
        - NOTE: Key for item '0:0' can be any ***INTEGER***.
    - `{"cascade" : {("foo", "faa") : bar}}`
      - Creates item 'foo' with accelerator 'faa' which calls 'bar'.
        
***Confused? Try this snippet:***

```
from ShrtCde.UI import *
func = lambda: print("foo")

root = mkRoot()
mkMenu(root, {"foo" : func, "cascade" : {"foo" : func, 0:0, ("foo", "faa") : func}})
root.mainloop()
```
___

## **mkLabel()**
***Creates and returns a Tkinter label. If image path is included, also returns image object***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the label on.
- `text`: (string) Text to display on the label.
- `image`: (string) Path to an image to display on the label.
- NOTE: Only use text OR image. Both cannot be used.

**KWARGS**

- `width`: (float) Width of the label.
- `height`: (float) Height of the label.
- `imgwidth`: (float) Width of the label's image.
- `imgheight`: (float) Height of the label's image.
- `font`: (tkinter font) Font for the label's text.
- `border`: (float) Size of the label's border.
- `relief`: (string) Relief setting of the label. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `fg`: (string) Color of the label's foreground.
- `bg`: (string) Color of the label's background.
- `hlcolor`: (string) Color of the label's highlight.
- `hlsize`: (float) Size of the label's highlight.
___

## **mkText()**
***Creates and returns a Tkinter text widget***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the Text object on.

**KWARGS**

- `default`: (string) Default text for the Text object.
- `width`: (float) Width of the Text object.
- `height`: (float) Height of the Text object.
- `font`: (Tkinter font) Font for the Text object's text.
- `border`: (float) Size of the Text object's border.
- `relief`: (string) Relief setting of the Text object. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `cursorwidth`: (float) Width of the Text object's cursor.
- `cursorfg`: (string) Color of the Text object's cursor.
- `fg`: (string) Color of the Text object's foreground.
- `bg`: (string) Color of the Text object's background.
- `hlcolor`: (string) Color of the Text object's highlight.
- `activehlcolor`: (string) Color of the Text object's highlight when active.
- `hlsize`: (float) Size of the Text object's highlight.
___

## **mkButton()**
***Creates and returns a Tkinter button. If image path is included, also returns image object***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the button on.
- `text`: (string) Text to display on the button.
- `image`: (string) Path to an image to display on the button.
- NOTE: Only use text OR image. Both cannot be used.

**KWARGS**

- `function`: (function) Function to assign to the button.
- `width`: (float) Width of the button.
- `height`: (float) Height of the button.
- `imgwidth`: (float) Width of the button's image.
- `imgheight`: (float) Height of the button's image.
- `font`: (Tkinter font) Font for the button's text.
- `border`: (float) Size of the button's border.
- `relief`: (string) Relief setting of the button. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `fg`: (string) Color of the button's foreground.
- `bg`: (string) Color of the button's background.
- `activefg`: (string) Color of the button's foreground when active.
- `activebg`: (string) Color of the button's background when active.
___

## **mkRadiobutton()**
***Creates and returns a Tkinter radio button. If image path is included, also returns image object***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the radio button on.
- `variable`: (StringVar, IntVar, DoubleVar, BooleanVar) The var which will be manipulated by the radio button.
- `value`: (Any) The value assigned to the radio button.
- `text`: (string) Text to display on the radio button.
- `image`: (string) Path to an image to display on the radio button.
- NOTE: Only use text OR image. Both cannot be used.

**KWARGS**

- `indicator`: (integer) Indicator value of the radio button.
  - `0`
  - `1`
- `default`: (string) Default selected option of the radio button.
- `function`: (function) Function to assign to the radio button.
- `width`: (float) Width of the radio button.
- `height`: (float) Height of the radio button.
- `imgwidth`: (float) Width of the radio button's image.
- `imgheight`: (float) Height of the radio button's image.
- `font`: (Tkinter font) Font for the radio button's text.
- `border`: (float) Size of the radio button's border.
- `relief`: (string) Relief setting of the radio button. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `fg`: (string) Color of the radio button's foreground.
- `bg`: (string) Color of the radio button's background.
- `activefg`: (string) Color of the radio button's foreground when active.
- `activebg`: (string) Color of the radio button's background when active.
- `selectbg`: (string) Color of the radio button's background when selected.
___

## **mkDropdown()**
***Creates and returns a Tkinter dropdown with StringVar / IntVar / DoubleVar / BooleanVar***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the dropdown on.
- `options`: (list, tuple) Options for the dropdown.

**KWARGS**

- `vartype`: (string, integer, float) Object to tell the function what type of var to return.
  - `None`, string: Tells function to return StringVar.
  - integer: Tells function to return IntVar.
  - float: Tells function to return FloatVar.
  - `'BOOL'`: (string) Tells function to return BooleanVar.
- `function`: (function) Function to assign to the dropdown.
- `width`: (float) Width of the dropdown.
- `height`: (float) Height of the dropdown.
- `font`: (Tkinter font) Font for the dropdown's text.
- `border`: (float) Size of the dropdown's border.
- `relief`: (string) Relief setting of the dropdown. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `fg`: (string) Color of the dropdown's foreground.
- `bg`: (string) Color of the dropdown's background.
- `activefg`: (string) Color of the dropdown's foreground when active.
- `activebg`: (string) Color of the dropdown's background when active.
- `hlcolor`: (string) Color of the dropdown's highlight.
- `hlsize`: (float) Size of the dropdown's highlight.
___

## **mkEntry()**
***Creates and returns a Tkinter entry with StringVar***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the Text object on.

**KWARGS**

- `default`: (string) Default text for the entry.
- `show`: (string) Character to show in place of actual entered characters in the entry.
  - Example:
    - `show='*'`: Every character entered in the entry will be replaced with the *.
- `width`: (float) Width of the entry.
- `font`: (Tkinter font) Font for the entry's text.
- `border`: (float) Size of the entry's border.
- `relief`: (string) Relief setting of the entry. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `cursorwidth`: (float) Width of the entry's cursor.
- `cursorfg`: (string) Color of the entry's cursor.
- `fg`: (string) Color of the entry's foreground.
- `bg`: (string) Color of the entry's background.
- `hlcolor`: (string) Color of the entry's highlight.
- `activehlcolor`: (string) Color of the entry's highlight when active.
- `hlsize`: (float) Size of the entry's highlight.
___

## **mkScale()**
***Creates and returns a Tkinter scale widget***
___
**Parameters**

- `root`: (Tk, Toplevel) Window object to display the scale on.
- `start`: (integer, float) Start position of the scale.
- `end`: (integer, float) End position of the scale.
- `orient`: (string) Orientation of the scale.
  - `'horizontal'` or Tkinter constant ``HORIZONTAL``: (string) Sets scale to horizontal orientation.
  - `'vertical'` or Tkinter constant ``VERTICAL``: (string) Sets scale to vertical orientation.

**KWARGS**

- `default`: (integer, float) Default position of the scale.
- `text`: (string) Text to show near the scale, depending on orientation.
- `mindist`: (integer, float) Minimum distance the scale can travel.
- `width`: (float) Width of the scale.
- `length`: (float) Length of the scale.
- `font`: (Tkinter font) Font for the scale's text.
- `border`: (float) Size of the scale's border.
- `relief`: (string) Relief setting of the scale. See [***Tkinter manual***](https://docs.python.org/3/library/tkinter.html).
  - `'raised'`
  - `'sunken'`
  - `'flat'`
  - `'ridge'`
  - `'solid'`
  - `'groove'`
- `troughcolor`: (string) Color of the scale's trough.
- `fg`: (string) Color of the scale's foreground.
- `bg`: (string) Color of the scale's background.
- `activefg`: (string) Color of the scale's foreground when active.
- `hlcolor`: (string) Color of the scale's highlight.
- `hlsize`: (float) Size of the scale's highlight.
___