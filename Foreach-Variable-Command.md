The `foreach` variable command takes a simple format string and a double-colon separated list of values and, for each value, builds a new string based on the format. Each built string is then concatenated together as a new double-colon separated list.

For instance:

    ${foreach:/path/%0/file.txt,one::two::three}

would result in:

    /path/one/file.txt::/path/two/file.txt::/path/three/file.txt

Any number of `%0` tags may be used in the format string, and all will be replaced by the same (current) iteration string.