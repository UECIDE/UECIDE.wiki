Is its possible to assign an "External Editor" command to allow quick editing of files from within UECIDE with the editor of your choice.

The command line takes the same form as any other key/value pair (but without the key portion) used globally throughout UECIDE's configuration files.  That is, a list of terms separated by double-colons (::). The use of the double-colon separator means that spaces can be included in terms without the use of quotes or other special ways of escaping similar special characters.

The full command line you specify us parsed by UECIDE's global string parser for embedded tokens and [[variable commands]] so any variable that exists within the UECIDE system at the time, or any setting that has been selected, may be embedded in the command.

The most useful variable is the ${filename} one which is replaced with the full path of the currently selected file when the editor is invoked.  So you might have a command line that looks something like:

    C:\Program Files\Notepad++\Notepad++.exe::${filename}

Or, on Linux, you might prefer something like:

    /opt/sublimetext/sublimetext::${filename}
