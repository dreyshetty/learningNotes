2. Return by Reference

    int& getGlobal() {
        static int g = 42;
        return g;
    }

    You don’t copy the object — you send a reference (address) to it.

    ... Compiler  ----  Converts reference return into pointer semantics — it returns the address of the object.
    ... Assembly  ----  mov rax, &g
                        ret
    ... Memory    ----  &g is a pointer (say 0x7ffdfb12), caller uses that to access the same memory.


    int& ref = getGlobal();
    ref = 100;                      // modifies the static variable g
    std::cout << getGlobal();       // prints 100

    Efficient (no copy made)
    Dangerous if the reference refers to something that goes out of scope — but here it’s safe because g is static.


    Important Rule of Thumb

        Never return a reference (or pointer) to a local (non-static) variable,
        because it will be destroyed when the function ends — leading to dangling reference and undefined behavior.

            Example of what not to do:

                int& bad() {
                    int x = 10;
                    return x;        // ❌ x is destroyed after function ends
                }

                int main() {
                    int& r = bad();  // r refers to memory that no longer holds x
                    std::cout << r;  // undefined behavior (could print garbage, crash, etc.)
                }


    int x = 10;

        compiler will give a name 'x' for the memory address say 100 where the value 10 is stored.

    int& ref = x

        Compiler will have a alias for the '100' which is same 'x' where value is stored .

    int* ptr = &x

        Compiler will have a name 'ptr' which is for the memory say 200 which will store the value '&x' --> '100' inside the 200