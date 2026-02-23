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


