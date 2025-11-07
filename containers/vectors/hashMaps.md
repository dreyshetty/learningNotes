    unordered_map<string, int> age;

    // Insert values
    age["Alice"] = 25;
    age["Bob"] = 30;
    age["Charlie"] = 28;

    // Access
    cout << age["Bob"] << endl; // 30

    // Check existence
    if (age.find("Alice") != age.end())
        cout << "Alice found\n";

    // Iterate
    for (auto& pair : age)
        cout << pair.first << " -> " << pair.second << endl;

    // Erase
    age.erase("Charlie");

    cout << "Size: " << age.size() << endl;

    return 0;

