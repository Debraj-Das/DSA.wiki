# Fast input and output in C++
```cpp
ios_base::sync_with_stdio(0);
cin.tie(0), cout.tie(0);
```

# Infinite single integer input
```cpp
int n;
vector<int> ar;
while(cin>>n){
    ar.push_back(n);
}
```

# Infinite double integer input
```cpp
int a, b;
vector<pair<int,int>> ar;
while(cin>>a>>b){
    ar.push_back(make_pair(a,b));
}
```