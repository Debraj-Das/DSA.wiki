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

# Random Vector Generator for given length
- given length vector
```cpp
vector<int> arr(const int n, const int l = 0, const int r = 1e9) {
	vector<int> ans(n);
    for (int i = 0; i < n; i++) {
		ans[i] = rng(l, r);
    }
	return ans;
}
```
- given length unique element vector
```cpp
vector<int> distinctElements(const int n, const int l = 0, const int r = 1e9) {
	vector<int> ans(n);
    set<int> used;
    for (int i = 0, x; i < n; i++) {
        do {
            x = rng(l, r);
        } while (used.count(x));

		ans[i]= x;
        used.insert(x);
    }
    return ans;
}
```
- given vector shuffle randomly
```cpp
void rnds(vector<int> &v) {
    shuffle(v.begin(), v.end(), random_number_generator); // shuffle syntex
}
```

# Tree generator for given length

```cpp
vector<pair<int,int>> tree(int n) {
    vector<pair<int, int>> edges;
    for (int i = 2; i <= n; ++i) {
        edges.emplace_back(rng(1, i - 1), i);
    }

    shuffle(edges.begin(), edges.end(), random_number_generator);
    for (pair<int, int> &e : edges) {
        if (rng() % 2) {
            swap(e.first, e.second);
        }
    }
    return edges;
}
```

# Graph generator for given node count and edges count
```cpp
vector<pair<int,int>> graph(const int n, const int m) {
	vector<pair<int,int>> ans;
    set<pair<int, int>> st;
    int u, v;
    for (int i = 0; i < m; i++) {
        do {
            u = rng(1, n - 1);
            v = rng(u + 1, n);
        } while (st.count(make_pair(u, v)));

        st.insert(make_pair(u, v));

        if ((u + v) & 1) {
            swap(u, v);
        }
		ans.push_back(make_pair(u,v));
    }

    st.clear();
    return ans;
}
```

# All together

```cpp
// clang-format off
std::mt19937 random_number_generator(std::chrono::steady_clock::now().time_since_epoch().count());
inline int rng(int l = 0, int r = 1e9){ return std::uniform_int_distribution<int>(l, r)(random_number_generator); }
// clang-format on

inline double rdd(int l = 0, int r = 100000) {
    double ans = rng(1000, 1000 * r);
    return ans / 1000;
}

const string a = "abcdefghijklmnopqrstuvwxyz";
const string A = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const string num = "0123456789";
const string spec = "!@#$%^&*";

inline char rdc() {
    const string source = a;
    const int n = source.size() - 1;

    return source[rng(0, n)];
}

string text(int len) {
    const string source = a + A + num + spec;
    const int n = source.size() - 1;

    string ans;
    while (len--) {
        ans.push_back(source[rng(0, n)]);
    }
    return ans;
}

vector<int> arr(const int n, const int l = 0, const int r = 1e9) {
	vector<int> ans(n);
    for (int i = 0; i < n; i++) {
		ans[i] = rng(l, r);
    }
	return ans;
}

vector<int> distinctElements(const int n, const int l = 0, const int r = 1e9) {
	vector<int> ans(n);
    set<int> used;
    for (int i = 0, x; i < n; i++) {
        do {
            x = rng(l, r);
        } while (used.count(x));

		ans[i]= x;
        used.insert(x);
    }
    return ans;
}

void rnds(vector<int> &v) {
    shuffle(v.begin(), v.end(), random_number_generator); // shuffle syntex
}

vector<pair<int,int>> tree(int n) {
    vector<pair<int, int>> edges;
    for (int i = 2; i <= n; ++i) {
        edges.emplace_back(rng(1, i - 1), i);
    }

    shuffle(edges.begin(), edges.end(), random_number_generator);
    for (pair<int, int> &e : edges) {
        if (rng() % 2) {
            swap(e.first, e.second);
        }
    }
    return edges;
}

vector<pair<int,int>> graph(const int n, const int m) {
	vector<pair<int,int>> ans;
    set<pair<int, int>> st;
    int u, v;
    for (int i = 0; i < m; i++) {
        do {
            u = rng(1, n - 1);
            v = rng(u + 1, n);
        } while (st.count(make_pair(u, v)));

        st.insert(make_pair(u, v));

        if ((u + v) & 1) {
            swap(u, v);
        }
		ans.push_back(make_pair(u,v));
    }

    st.clear();
    return ans;
}
```