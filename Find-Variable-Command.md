The `find` variable command, given a filename and a double-colon separated list of paths, searches through each path until the filename is found.  The full path of the first matching file is returned.

For instance:

    ${find:myfile.txt,/path/one::/path/two::/path/three}

might, if `myfile.txt` exists in `/path/two`, return:

    /path/two/myfile.txt
