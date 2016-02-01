The `math` variable command takes a list of mathematical operations in Reverse Polish Notation (RPN) and calculates the result.

Reverse Polish Notation is a stack-based mathematical calculation system whereby each term is either a value which is pushed on to the stack, or an operator which pops values off the stack to perform a calculation - the result of which is then pushed back on to the stack. If all went according to plan there should only be one value left on the stack at the end which is the final result of the calculation.

For instance to calculate 3 + 4 = 7 you would use:

    4,3,+

That is - push the value 4 then the value 3 on to the stack, then call the + operator.  The + operator pops two values from the stack (3 then 4) and adds them together.  The result (7) is then pushed to the stack.

More complex formulae may be built up quite easily using this system, for instance ((3+4)/2)*5 which normally needs brackets to set the order of precedence would, in RPN, be written thus:

    4,3,+,2,/,5,*

To take that step by step and show the current stack content:

    Operation                                       Stack
    Push 4                                          4
    Push 3                                          4, 3
    Add (pop 3, pop 4, add, push 7)                 7
    Push 2                                          7, 2
    Divide (pop 2, pop 7, divide, push 3.5)         3.5
    Push 5                                          2.5, 5
    Multiply (pop 5, pop 3.5, multiply, push 17.5)  17.5

And the result is 17.5

In UECIDE that same sum would be written:

    ${math:4,3,+,2,/,5,*}
