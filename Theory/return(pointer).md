3. Return by Pointer

    int* makePtr() {
        int* p = new int(10);
        return p;
    }

    Explicitly returns a memory address.
    This is the same idea as by-reference — just explicit.
    The caller receives a memory address pointing to heap-allocated data.

    Heap:
        0x600000 → [10]

        Return register (rax): 0x600000

        Caller can later access the heap data through that address.


    int x = 10;

        compiler will give a name 'x' for the memory address say 100 where the value 10 is stored.

    int& ref = x

        Compiler will have a alias for the '100' which is same 'x' where value is stored .

    int* ptr = &x

        Compiler will have a name 'ptr' which is for the memory say 200 which will store the value '&x' --> '100' inside the 200