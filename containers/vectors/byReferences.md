vector<int> twoSum(vector<int>& nums, int target)


1. vector<int>& nums

    The '&' in arguments refers to a 'reference' of the already made vector of type int vector<int> 
        It can access(fetch) and modify(add and delete) that directly 
        No copies are made.

Example:
    void modifyVector(vector<int>& nums) {
        nums.push_back(42); ------------------->  Modifies the original vector
    }
