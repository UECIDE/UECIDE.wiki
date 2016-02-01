Internal variables in UECIDE belong to one of a number of *scopes*.  Each scope represents one object within the current working environment.  Each scope within the IDE can be layered on top of each other in a pre-defined order to generate what is known as the *merged scope* where variables in a higher level scope replace (or override) those in a lower level scope.  The current scopes, from the top layer down, are:

Sketch scope
------------

This contains variables defined either within the sketch itself using

     #pragma parameter key=value

or within the `sketch.cfg` file stored in the sketch folder.

Option scope
------------

Options are defined by other scopes and are used to build up the [Options sub-menu](options) in the Hardware menu. The values in the Option scope are set by the selection of an item in the Options sub-menu.

Board scope
-----------

The board scope is the top layer of the so-called *hardware scopes*.  It contains values that are specific to the currently selected board.  It combines with the two lower scopes to define a complete compilation environment. Typically this defines things like which MCU is in use, the speed of the board, and any board-specific compilation flags.

Core scope
----------

The core scope defines everything needed by the currently selected core.  This includes any core-specific compilation flags, locations of files that need to be compiled, special libraries, etc.

Compiler scope
--------------

The lowest level of the hardware scopes is the compiler scope. This defines the basic commands needed to compile files.  In general this scope's values often include specific references to values in the higher scopes to build the complete commands. What values are required from higher scopes is entirely compiler specific and is not defined anywhere except by the compiler itself.

Quite what goes into which of the three lowest scopes is somewhat subjective.  In general though, if a value can be shared amongst several objects of the same scope it will be defined in the next lowest scope. Any objects of the higher scope that would need a special value will then define their own copy of the value which overrides the value inherited from below.