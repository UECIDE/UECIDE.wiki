The `exec` variable command uses UECIDE's internal execution environment to execute a provided key in the [merged scope](Property Scopes).  If the key was executed successfully the value "true" is returned, otherwise "false" is returned.

For example:

    ${exec:compile.c}