The `env` variable command looks up a value in the current execution environment of UECIDE (*Environment Variables*).  These are defined by the operating system that UECIDE is running under, and may include many different things.

It uses the `System.getenv()` function in Java to retrieve the current environment and then find the requested key (if available).

For instance, the code:

    ${env:HOME}

should return the home directory of the current user.