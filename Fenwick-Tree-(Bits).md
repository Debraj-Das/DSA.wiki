# base implementations of Fenwick tree in c++

**one base indexing**
```cpp
 vector<int> bit;

 // Standard BIT Update: Adds val to index idx
 void update(int idx, int val) {
     for (; idx < (int)bit.size(); idx += idx & -idx)
         bit[idx] += val;
 }

 // Standard BIT Query: Returns sum from 1 to idx
 int query(int idx) {
     int sum = 0;
     for (; idx > 0; idx -= idx & -idx)
         sum += bit[idx];
     return sum;
 }

```