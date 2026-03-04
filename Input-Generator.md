# generated different type of basic input
- random integer number generator
```cpp
std::mt19937 random_number_generator(std::chrono::steady_clock::now().time_since_epoch().count());
inline int rng(int l = 0, int r = 1e9){ return std::uniform_int_distribution<int>(l, r)(random_number_generator); }
```
- random double number generator
```cpp
inline double rdd(int l = 0, int r = 100000) {
   double ans = rng(1000, 1000 * r);
   return ans / 1000;
}
```
- Different type character group
```cpp
const string a = "abcdefghijklmnopqrstuvwxyz";
const string A = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const string num = "0123456789";
const string spec = "!@#$%^&*";
```

- Random char
```cpp
inline char rdc() {
   const string source = a;
   const int n = source.size() - 1;

   return source[rng(0, n)];
}
```
- Random string with given length
```cpp
string text(int len) {
    const string source = a + A + num + spec;
    const int n = source.size() - 1;

    string ans;
    while (len--) {
        ans.push_back(source[rng(0, n)]);
    }
    return ans;
}
```

# 