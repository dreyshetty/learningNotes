1.  Allocator:
        std::vector uses std::allocator<int> by default.

        For empty return {}:
            std::allocator<int>::allocate(0) → returns nullptr (no allocation).
            For non-empty return {i, j}:
            std::allocator<int>::allocate(2) → allocates heap memory for 2 integers.