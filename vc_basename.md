The `basename` variable command strips out path and (optionally) extension information from a filename and returns just the name of the file.  For instance, given the filename:

    /path/to/my/file.txt

the variable command:

    ${basename:/path/to/my/file.txt,.txt}

will return:

    file

If the extension is omitted:

    ${basename:/path/to/my/file.txt}

returns:

    file.txt