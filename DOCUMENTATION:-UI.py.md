# UI.py
***Module for GUI-making with [Tkinter](https://docs.python.org/3/library/tkinter.html).***

## **mkRoot()**
***Creates a Tkinter window and returns the Tk / Toplevel object***
___

**Parameters:**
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
