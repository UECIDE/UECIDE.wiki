Synopsis
--------

    __builtin_append::filename::Text to append to the file

Description
-----------

Append text to a file

This is great for adding to a log-file or building up an external list of items in a file.  The text automatically has a line-feed appended to the end.

Example
-------

    __builtin_append::${build.path}/log.txt::Build started
