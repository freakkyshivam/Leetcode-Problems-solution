
# Single Number  (136)

```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int ans = 0;
        for(int i : nums){
             ans ^= i;
        }
        return ans;
    }
};
```

# Single Number 2 (137)

```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        unordered_map<int,int> freq;
        int res = 0;
        for(int i : nums){
            freq[i]++;
        }


        for(auto pair : freq){
            if(pair.second == 1){  // pair.second return the freq of each element
                res = pair.first;  // pair.first return the elementp
            }
        }

        return res;
    }
};
```

# Single Number 3 (260)

```cpp
class Solution {
public:
    vector<int> singleNumber(vector<int>& nums) {
        unordered_map<int,int> frq; 
        vector<int>res;
       for(int i : nums){
        frq[i]++;
       } 

       for(auto pair : frq){
        if(pair.second == 1){
           res.push_back(pair.first);
        }
       }
       
       return res;
    }
};
```

# Maximum Subarray (153)
```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {

        int maxSum  = INT_MIN;
        int currSum = 0;

        for(int ele: nums){
            currSum += ele ;
            maxSum = max(maxSum, currSum);

            if(currSum < 0){
                currSum = 0;
            }
        }
        return maxSum;
        
    }
};
```

# Two Sum (1) 

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
       vector<int>res;
       for(int i =0; i<nums.size(); i++){
        for(int j = i+1; j<nums.size(); j++){
            if(nums[i] + nums[j] == target){
                res.push_back(i);
                res.push_back(j);
                break;
            }
        }
       }
     return res;
    }
};
```


# Palindrom Number (9)

```cpp
class Solution {
public:
    bool isPalindrome(int x) {
       if(x < 0) return false;
        long int temp = x;
        long int rev = 0;
        while(x > 0){
            rev = rev*10 + x % 10 ;
            x = x/10;
        }
        if(rev==temp){
            return true;
        }
        return false;
    }
};
```


# Power of Two (231)
```cpp
class Solution {
public:
    bool isPowerOfTwo(int n) {
        if(n<1) return false;
       else if(n == 1) return true;
      else{
        while(n % 2 == 0){
            n = n/2;
        }

        if(n == 1) return true;
        else return false;
      }
        return false;
    }
};
```


# Fibonacci Number (509)

```cpp
class Solution {
public:
    int fib(int n) {
        if( n == 0) return 0;
        if( n == 1 || n == 2) return 1;
        // return fib(n-2) + fib(n-1);

        int ft = 0;
        int st = 1;
       

        for(int i =1; i<=n; i++){
             int next = ft+st;
             ft = st;
             st = next;
        }

        return ft;
    }
};
```


# N-th Tribonacci Number (1137)

```cpp
class Solution {
public:
    int tribonacci(int n) {
        if( n == 0) return 0;
        if( n == 1 || n == 2) return 1;
    
        long long ft = 0;
        long long st = 1;
        long long tt = 1;

        for(int i =1;i<=n; i++){
            long long next = ft + st + tt;
            ft = st;
            st = tt;
            tt = next;
        }

        return ft;
    }
};
```

# Majority Element (169)
```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        	 
 		int freq = 0, ans = 0;

        for(int i =0; i<nums.size(); i++){
            if(freq == 0){
                ans = nums[i];
            }

            if(ans == nums[i]){
                freq++;
            }else{
                freq--;
            }
        }
 		 
     return ans;
    }
};
```

# Pow(x,n) (50)
```cpp
class Solution {
public:
    double myPow(double x, int n) {
        double ans = 1;
        if(n == 0 ) return 1.0;
        if(x == 1) return 1.0;
        if(x==0) return 0.0;
        if(x == -1 && n%2 == 0) return 1.0;
        if(x == -1 && n%2 != 0) return -1.0;

      long num = n;

        if(n<0){
            x = 1/x;
            num = -num;
        }

        while(num > 0){
            if(num %2 == 1){
                ans *= x;

            }
            x *= x;
            num /=2;
        }
        return ans;
    }
};
```

# Best time to buy and sell stock (121)
```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int maxProfit = 0, bestBuy = prices[0];

        for(int i =1; i<prices.size(); i++){
            if(prices[i] > bestBuy){
                maxProfit = max(maxProfit, prices[i]-bestBuy);
            }

            bestBuy = min(bestBuy, prices[i]);
        }
        return maxProfit;
    }
};
```

# Find all duplicates in an array  (442)
```cpp
class Solution {
public:
    vector<int> findDuplicates(vector<int>& nums) {

        unordered_map<int,int> res;
        vector<int> ans;

        for(int i : nums){
            res[i]++;
        }


            for(auto pair : res){
                if(pair.second == 2){
                    ans.push_back(pair.first);
                }
            }

        return ans;
        
    }
};
```

# Container with most water (11)
```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int ans = 0;
        int i =0; 
        int j = height.size() -1;
       
              while(i<j){
                int w = j-i;
            int h = min(height[i], height[j]);
            ans = max(h*w, ans);
                 
                 height[i]<height[j] ? i++ : j--;  
                
                }
 

        return ans;
    }
};
```

# Two sum 2 - Input array is sorted (167)
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        vector<int>ans;

        int i =0, j = numbers.size() - 1;
           

        while(i < j){
             int sum = numbers[i] + numbers[j];
            if(sum == target){
                ans.push_back(i+1);
                ans.push_back(j+1);
                return ans;
            }else if(sum < target){
                i++;
            }else {
                j--;
            }
        }



        return ans;
    }
};
```

#  Apply Transform Over Each Element in Array (2635)
```cpp
/**
 * @param {number[]} arr
 * @param {Function} fn
 * @return {number[]}
 */
var map = function(arr, fn) {
    let result = [];
    for (let i = 0; i < arr.length; i++) {
        result.push(fn(arr[i],i));
    }
    return result;
};
```

# Merge Sorted array (88)
```cpp
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {

        int i = m-1, j = n-1, k = m + n -1;

        while( i >=  0 && j >= 0){
            nums1[k--] = (nums1[i]>nums2[j]) ? nums1[i--] : nums2[j--];
        }

        while(j >= 0){
            nums1[k--] = nums2[j--];
        }
    }
};
```

# Contains Duplicate (217)
```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        int i =0 , j = 1;
        sort(nums.begin(), nums.end());
        while(j < nums.size()){
            if(nums[i] == nums[j]){
                return true;
            }
            i++;
            j++; 
        }
        return false;
    }
};
```

# Valid Anagram (242)
```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
      
        if(s.size() != t.size()) return false; 
        int count[26] = {0};
        for(int i : s) count[i - 'a']++;
         for(int i : t) count[i-'a']--;
        for(int i = 0; i<26; i++) if(count[i] != 0) return false;
        return true;
    }
};
```

# Water Bottels (1518)

```cpp
class Solution {
public:
    int numWaterBottles(int numBottles, int numExchange) {

        int res = numBottles;

        while(numBottles >=numExchange){
            int newBottles = numBottles/numExchange;
            int remainingBottles = numBottles%numExchange;
             res = res + newBottles;
             numBottles = newBottles + remainingBottles;
        }

         return res;
    }
};
```

# Add to Array-Form of Integer (989)

```cpp
class Solution {
public:
    vector<int> addToArrayForm(vector<int>& num, int k) {
    //    string sum = "";

    //     for(int i : num){
    //         sum += to_string(i);
    //     }

    //    long long result = stoll(sum) + k;
    //     num.clear();
    //     string ans = to_string(result);

    //    for (char c : ans) {
    //     int n = c - '0';    
    //     num.push_back(n);
    // }

        int i = num.size() - 1;
        vector<int> res;

        while( i >= 0 || k > 0){
            if( i >= 0){
                 k += num[i];
                   i--;
            }
           
            res.push_back(k % 10);
            k = k/10;
          
        }
            reverse(res.begin(), res.end());
        return res;
    }
};
```

# Maximum Product of Two Elements in an Array (1464)

```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int n = nums.size() - 1;
        return ((nums[n] - 1) * (nums[n-1] - 1));
    }
};
```
   
# Valid Palindrome (125)


   ```cpp
    class Solution {
public:
    bool isPalindrome(string s) {
        if(s.length() == 0){
            return true;
        }

        string result = "";

     for (char c : s) {
        if (isalnum(c)) {               
            result += tolower(c);      
        }
     }

        int i =0;
        int j = result.length() - 1;

             while(i<j){
             if(result[i] != result[j]){
                return false;
            } 
            i++;
            j--;
        }

        return true;
    }
};
```


# Median of Two Sorted Arrays (4)

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        
         vector<int>res;
        int i =0,j=0;
        while(i < nums1.size() && j < nums2.size()){
            if(nums1[i] <= nums2[j]){
                res.push_back(nums1[i++]);
            }else{
                res.push_back(nums2[j++]);
            }
          
        }
        
        while( i < nums1.size()){
                res.push_back(nums1[i++]);
        }
        
         while( j < nums2.size()){
                res.push_back(nums2[j++]);
        }

          double ans = 0;
        int r = 0, s = res.size() - 1;
        if(res.size()%2 != 0){
            ans = res[res.size()/2];
        }else{
           
            while( r < s){
                 
                if(r == s-1){
                    ans = double(res[r] + res[s])/2;
                }
                r++;
                s--;
            }
        }
        

        return ans;
    }
};
```

# Missing Number (268)
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        
        int n = nums.size() + 1;

        int sum = 0;
        int actualSum = (n*(n-1))/2;

        for(int i : nums){
            sum += i;
        }

        return actualSum - sum;
    }
};
```

#  Squares of a Sorted Array (977)
```cpp
class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        
        for(int i =0; i<nums.size() ; i++){
            nums[i] = nums[i] * nums[i];
        }

        sort(nums.begin(), nums.end());

        return nums;
    }
};
```

# Remove Element (27)

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        auto it = remove(nums.begin(), nums.end(),val); 
        // it rearranges the elements so that all elements not equal to val are moved to the front of the vector.   
        nums.erase( it, nums.end());
         int k = nums.size();
         return k;
    }
};
```