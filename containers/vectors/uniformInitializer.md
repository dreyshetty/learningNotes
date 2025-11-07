1. Uniform Initialization & Allocator

    {} = Uniform Initialization (C++11):
    
        vector<int> v{1, 2}; → Uses std::initializer_list<int> constructor.

        return {i, j}; → Compiler deduces vector<int> from return type → uses vector<int>::vector(initializer_list<int>).