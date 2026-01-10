# Fast input and output in C++
```cpp
ios_base::sync_with_stdio(0);
cin.tie(0), cout.tie(0);
```

# Infinite integer input
```cpp
int n;
vector<int> ar;
while(cin>>n){
    ar.push_back(n);
}
```