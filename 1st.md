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
   