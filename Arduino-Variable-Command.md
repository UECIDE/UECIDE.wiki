The `arduino` variable command loads an Arduino-formmatted configuration file (as used by the Arduino IDE) and returns the value of the requested key:

Format:

    ${arduino:filename.txt,key}

For instance, to access the file `config.txt` and get the value of `name` you would use:

    ${arduino:config.txt,name}

