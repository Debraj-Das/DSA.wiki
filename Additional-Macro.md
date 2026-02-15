# Here some common use Macro list

```cpp
template <class T>
constexpr T maxl = numeric_limits<T>::max();
template <class T>
constexpr T minl = numeric_limits<T>::min();

const long long mod = 1e9 + 7;
const long long inf = mod*mod;
const long double ep = 0.0000001;
const long double pi = acos(-1.0);

#define setpr(x) cout << setprecision(x) << fixed

template <class T> 
using pq = priority_queue<T>;

template <class T> 
using pqg = priority_queue<T, vector<T>, greater<T>>;
```