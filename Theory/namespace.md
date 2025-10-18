using namespace std;

By default, all things in <iostream> are in the std:: namespace.

So std::cout, std::cin, etc.

using namespace std; tells the compiler:

"If I write cout, assume I mean std::cout."

Note: In large projects, using using namespace std; globally is discouraged. It can cause naming conflicts. But it's okay in small/simple programs.