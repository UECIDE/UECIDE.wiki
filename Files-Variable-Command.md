The `files` variable command returns a comma-separated list of files in a folder which have the specified extension.  For instance:

    ${files:/home/fred/extra,*.cpp}

might return the text:

    /home/fred/extra/file1.cpp,/home/fred/extra/file2.cpp,/home/fred/extra/otherfile.cpp
