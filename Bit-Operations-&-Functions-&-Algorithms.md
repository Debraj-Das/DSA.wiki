# Standard Operations and Functions Support in g++

## Standard Operations in C++
- `|` : bits or operations
- `&` : bits wise Operations
- `~` : bits inversion Operations
- `<<` : Left shift ( $(x<<k) == (x*2^k)$ )
- `>>` : Right shift ( $(x>>k) == (x/2^k)$ )

## Standard Bit wise Functions Support in g++ compiler
```c++
// builtin bit function for C++
__builtin_clz(4); // count the leading zero in a number Ans: 27
__builtin_clzll(4); // for long long Ans: 59
__builtin_ctz(16); // count the loading zero for a integer Ans: 4
__builtin_ctzll(1024); // for long long
__builtin_popcount(1203); // count the bit ones in any number Ans : 6
__builtin_popcountll(120341ll); // for long long
```

## Find the MSB (Most Significant Bit)
```c++
int msb = (sizeof(n)*CHAR_BIT - __builtin_clz(n); // n : int datatype
```

## Find the LSB (Least Significant Bit)
```c++
int lsb = __builtin_ctz(n); // n: int datatype
```

## Set Representations using bit of int or long long
- In `int set` variable, $i_th$ bit is one then element of $i_{th}$ present else $i_{th}$ element absent.
- n elements all subset and subset == 0 is means no element present so it is $\Phi$
```cpp
for(int subset = 0 ; subset < (1<<n) ; subset++){
    // subset is subset of n element set
    for(int i = 0 ; i < n ; i++){
        if((subset>>i)&1){
            // i_th element present in that subset and can be use according our need
        }else{
           // i_th element absent in that subset and can be use this information according our need
        }
    }
}
```
- Also we can iterated over all nonempty subset of given set
```cpp
for (int subset = set ; subset; subset = (subset-1)&set){
    // subset of set variable
}
```
- $i_{th}$ bit set, remove, toggle
```cpp
n = (n|(1<<i)); // set i_th bit
n = (n&(~(1<<i))); // remove i_th bit
n = (n^(1<<i)); // toggle i_th bit
```
- Set Operations in bitwise
    - Union: `a|b`
    - Intersections: `a&b`
    - complement: `~a`
    - different: `a&(~b)`

# Algorithm using Bits

## Bits wise Operations and Merge bits wise result according their present
- n element array, pair wise xor, and, or operations result sum


## MST and LST according choice For Greedy Options
- Need to finding problem



## Bit Dynamic Programming using set representations of bits
- For Given Elevator which maximum capacity is W and there are n people to use it and also given their weight, we need to find the minimum number of rides to completed the work. (Bit dynamic programming $O(n*2^n))
