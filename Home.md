Welcome to the DSA wiki!

# Key ideas for problem solving in DSA

## Learning Pyramid
![blooms-revised-taxonomy](https://github.com/user-attachments/assets/9f993c5f-b6d3-406a-98c6-79344558cde0)

## My definitions of Competitive programming
Competitive Programming is the art of writing code instructions that produce the correct output for every input, while staying within the computer's time and memory limits.

# How to mastery the competitive programming field
- [ ] Valid Environment
- [ ] Repeated Experiences
- [ ] Timely Feedback
- [ ] Challenging Myself for improving the Skill to boundary...


# find the all the subset of a set
```cpp
for(int subset = set; subset; subset = (subset-1)&set){
      // code
}
```

# Template for C++

```cpp
/*
   "You cannot believe in God until you believe in yourself."
                                          by Swami Vivekananda
*/
#pragma GCC optimize("Ofast")
#pragma GCC optimize("unroll-loops")

#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;
const char el = '\n';
const char sp = ' ';

inline void solve();

int32_t main(){
   ios_base::sync_with_stdio(0);
   cin.tie(0), cout.tie(0);

   int TC = 1;
   // cin >> TC;
   for (int i = 0; i < TC; i++){
      // cout<<"case "<<(i+1)<<": ";
      solve();
      cout << '\n';
   }

   return 0;
}

void solve(){

   return;
}

```

# Complied Command for C++
```sh
c++ -Wall -Wconversion -Wfatal-errors -g -std=c++17 -DLOCAL
```
- if g++ support `-fsanitize=undefined,address` this, then you can add it. it is for debugging memory related errors
- `-Wall` flag for show all the warning
- `-Wconversion` flag for showing all the conversion related warning
- `-Wfatal-errors` flag instructs the compiler to stop immediately after the very first error it encounters
- `-g` help gdb for mapping variable name at execute time
- `-DLOCAL` for identified the local system for macro usages
- `-std=c++17` for use standard c++ 17 usage

 
# All Subset of set

```cpp
for(int subset = set ; subset ; subset = (subset-1)&set){
    // bit representations of set
}

``` 