# base implementations of Fenwick tree in c++

**one base indexing**

## init the bit
```cpp
vector<int> bit;

void init(int n){
    bit.assign(n+1, 0);
}
```

## update the id indexs: Adds val to index id
```cpp
 void update(int id, int val) {
     for (; id <= n; id += id & -id)
         bit[id] += val;
 }
```

## query the bit: Returns sum from 1 to id
```cpp
 int query(int idx) {
     int sum = 0;
     for (; id > 0; id -= id & -id)
         sum += bit[id];
     return sum;
 }
```