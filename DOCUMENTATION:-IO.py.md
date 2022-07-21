# IO.py
***Module for reading/writing files***

## **readf()**
***Reads file at path and returns data according to setting***
___

**Parameters:**
- `path`: (string) Path to the file.
- `settings`: (string) Read settings for the file.
  - `'r'`: (string) Reads and returns the file content as string.
  - `'rl'`: (string) Reads and returns first line of the file as string.
  - `'rls'`: (string) Reads and returns the file content as list.
- `encoding`: (string) Encoding to use when opening the file.
___

## **writef()**
***Writes to file at path according to settings***
___

**Parameters:**

- `path`: (string) Path to the file.
- `settings`: (string) Write settings for the file.
  - `'w'`: (string) Overrides the whole file and writes data.
  - `'a'`: (string) Adds data to the file, without changing existing data.
  - `'x'`: (string) Creates a new file and writes data. Only works if no file with the same name exists at path.
- ``encoding``: (string) Encoding to use when opening the file.
___

## **findf()**
***Checks if file at path exists. Returns True if it does; otherwise False***
___

**Parameters**

- `path`: (string) Path to the file.
___