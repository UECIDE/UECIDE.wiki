The `join` variable command will take a double-colon separates list of terms and join them together into a single string separated by a given concatenation value.

For instance:

    ${join:one::two::three,*}

will return:

    one*two*three
