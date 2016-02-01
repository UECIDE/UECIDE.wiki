The `char` variable command interprets a hexadecimal value in the form `0xNN` between `0x00` and `0xFF` and converts it to a single ASCII character.

For instance the code:

    ${char:0x87}

results in the letter `W` being inserted.  This is especially useful when non-printable characters are needed in a variable.