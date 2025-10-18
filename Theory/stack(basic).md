________________________________

int f() {
    int x = 5;
    return x;
}

int main() {
    int y = f();
}

_______________________________


1️⃣ Program starts
    Stack:
        [ main() frame ]   ← main is running


2️⃣ main calls f()
    Stack:
        [ f() frame ]      ← top box (new)
        [ main() frame ]


            Inside f():

            Memory for x is reserved (4 bytes on most systems).
            Suppose x lives at memory address 0x1000.
            You put the number 5 in those bytes.



3️⃣ return x;

CPU copies the value (5) into a temporary register.
Then the f() stack frame is removed.

    Stack:
        [ main() frame ]   ← f() box is gone



4️⃣ main() receives the value

The return value (5) is placed into y’s 4 bytes.

    Stack:
        [ main() frame ]
            int y = 5;



✅ The caller = the function that called another function (here, main() is the caller of f()).

So when we say “the value is copied into the caller’s space”,
Meaning:

The 4 bytes that used to store x are gone,
but a new 4-byte copy is made in the caller’s variable (y).


____________________________________

int& getGlobal() {
    static int g = 42;
    return g;
}

int main() {
    int& ref = getGlobal();
    ref = 100;
}

_______________________________________

Returning a reference — memory-wise


Here’s what happens:

1️⃣ When getGlobal() runs for the first time:

    g is put in static memory (not the stack).
    Suppose at address 0x5000, bytes [42 00 00 00].


2️⃣ The function returns a reference, which is just a pointer — an address — to those bytes.
    So the return value is basically “→ 0x5000”.


3️⃣ The stack frame for getGlobal() disappears, but g stays alive (because it’s static).


4️⃣ In main(), ref is created as an alias for those bytes at 0x5000.
    When you do ref = 100;, the bytes at 0x5000 become [64 00 00 00] (100 in binary).
