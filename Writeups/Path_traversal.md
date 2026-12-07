# Lab 1: File path traversal, simple case

- escape the directory to the root directory: the application stores images in `/var/www/images`; we traverse up to the root directory using the `../` sequence
- payload to read data: `../../../etc/passwd`

# Lab 2: File path traversal, traversal sequences blocked with absolute path bypass

The application blocks the `../` sequence, but treats the supplied filename as relative to a default working directory — so the payload is simply the absolute path `/etc/passwd`.

- the app builds the path as `/var/www/images/` + `filename`
- with `filename=/etc/passwd`, this becomes `/var/www/images//etc/passwd` — the file system drops the `/var/www/images` prefix (since the joined value starts with `/`, i.e. is absolute) and retrieves `/etc/passwd`

# Lab 3: File path traversal, traversal sequences stripped non-recursively

The application strips the `../` sequence non-recursively, so it can be bypassed by nesting the sequence, such as `....//`.

- payload: `....//....//....//etc/passwd`

# Lab 4: File path traversal, traversal sequences stripped with superfluous URL-decode

The server decodes the input and checks it with its filter, which blocks `../`. This defense can be bypassed with double URL-encoding: the filter only sees the result of the first decode (which doesn't contain `../`) and lets it through; the application then performs a superfluous second decode, which reveals `../` and retrieves the data.

- payload: `%25%32%65%25%32%65%25%32%66%25%32%65%25%32%65%25%32%66%25%32%65%25%32%65%25%32%66etc/passwd`

# Lab 5: File path traversal, validation of start of path

The application requires the file path to start with the expected base folder `/var/www/images`.

- bypass by using `/var/www/images/../../../etc/passwd`

# Lab 6: File path traversal, validation of file extension with null byte bypass

The application requires the filename to end with `.png`.

- bypass by using a null byte to terminate the string: the application validates the extension, but the underlying file system cuts off the string at the null byte and retrieves the file anyway
- payload: `../../../etc/passwd%00.png`
