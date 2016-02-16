Synopsis
--------

    __builtin_ecma::filename.js[::arg1[::arg2[::arg3...]]]

Description
-----------

Executes the provided JavaScript file. This is done by calling the function `run(...)` within the context of the editor. Any arguments provided to the command are passed as parameters to the `run(...)` function.

Example
-------

    __builtin_ecma::code.js::${build.path}

    Loads code.js and calls, for example, `run("/tmp/build-870a19b0-af3e-47dd-b85f-a3912eeddd99");`