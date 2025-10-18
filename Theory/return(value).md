1. Return by Value

    int f() {
        int x = 5;
        return x;  ------------> returns a copy of x
    }

    Copy the result into the caller’s memory.

    ... Source Code ---- Function returns "x"
    ... Compiler    ---- Generate the code that copies the value of 'x' into a CPU register (Ex: eax in x86) before executing ret instruction.
    ... Assembly    ---- 
                Example: mov eax, 5
                         ret

    return-by-value = value, lives on the stack, copied to a register, then to the caller.

    int y = f(); // y = 5
    y = 10;      // doesn't affect anything inside f()

