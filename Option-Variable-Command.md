The `option` variable command returns the value for a key in the [option scope](Property Scopes).  The option scope is a special scope which is defined by what is selected in the Options sub-menu.

The actual keys are automatically crafted from the possible option settings.

For instance, given the option settings:

    options.optimize.name=Optimization
    options.optimize.default=size
    options.optimize.purge=true
    options.optimize.size.name=Smallest size
    options.optimize.size.flag=-Os
    options.optimize.speed.name=Fastest execution
    options.optimize.speed.flag=-O3

the option key for the `flag` entry would be `optimize.flag` and the actual value will be defined by which menu is selected. That is, it will be mapped internally to one of `options.optimize.size.flag` or `options.optimize.speed.flag` depending on if *Smallest size* or *Fastest execution* were selected in the option menu.

In the variable command that would look like:

    ${option:optimize.flag}
