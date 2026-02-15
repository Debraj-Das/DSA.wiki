# Square Root Decompositions
- For $n \le 10^5$ , block = 320 and $n \le 2*10^5$ , block = 450
- Operations need to Associative
- no need to Remove Operations
- We can store the complex data structure for every block wise
- Also We can update the points in $O(\sqrt{n})$ time complexity for every update
- Range Query in $O(\sqrt{n})$ TC for every query
- Also we can update Range using lazy value

```cpp
void solve() {
    int n, q;
    cin >> n >> q;

    vector<int> ar(n);
    for (int &e : ar) cin >> e;

    const int block = 450; // n <= 2*10^5
    vector<ll> sq((n - 1 + block) / block, 0);
    for (int i = 0; i < n; i++) {
        sq[i / block] += ar[i];
    }

    int l, r;
    while (q--) {
        cin >> l >> r;
        l--, r--;
        ll ans = 0;
		
        int c_l = l / block, c_r = r / block;
        if (c_l == c_r)
            for (int i = l; i <= r; ++i) ans += ar[i];
        else {
            for (int i = l, end = (c_l + 1) * block - 1; i <= end; ++i)
                ans += ar[i];
            for (int i = c_l + 1; i <= c_r - 1; ++i) ans += sq[i];
            for (int i = c_r * block; i <= r; ++i)  ans+= ar[i];
        }
        cout << ans << el;
    }

    return;
}


```