# Split Function
- there are no default split function present, My **implement** Split Algorithm

```cpp
vector<string> split(string &s, char delimiter = '\n'){
	stringstream ss(s);
	vector<string> ans;
	string t;
	while(getline(ss, t, delimiter)){
		ans.push_back(t);
	}
	return ans;
}
```

- **example of use**
```cpp
void solve() {
	string s;
	getline(cin,s);

	char delimiter;
	cin>>delimiter;

	vector<string> ans = split(s, delimiter);
	for(string &p: ans){
		cout<<p<<el;
	}

    return;
}
```

# Pattern Matching: KMP Algorithm
- lps array: vector<int>(n+1,-1). Default all lps value -1
- lps[i] : length of longest proper suffix which is equal to prefix in s[0,1,...,i] sub-string.
- *proper* means $i_{th}$ not include in prefix
- lsp is index base 1 and s is index base 0, size of s is n

```cpp
vector<int> kmp(const string &s) {
    const int n = s.size();
    vector<int> lps(n + 1, -1);
    for (int i = 0, j = -1; i < n; i++, j++, lps[i] = j) {
        while (j != -1 and s.at(j) != s.at(i)){
            j = lps[j];
		}
    }

    return lps;
}
```

- **use Case**
```cpp
void solve() {
    string s;
    cin >> s;

	vector<int> lps = kmp(s);
    for (size_t i = 1; i <= s.size(); i++) {
        cout << i << " : " << s[i - 1] << ' ' << lps[i] << el;
    }

    return;
}
```

- *test case*
- input: `abacabab`
- lps array: 0 0 1 0 1 2 3 2

# Manachar Algorithm to find the longest Palindrome
- Manachar Algorithm is very efficient algorithm O(n)
- It has two vector $d_{odd}$ and $d_{even}$ and both zero base index
- $d_{odd}$ is odd length palindrome with $d_{odd}[i]$ = $i_{th}$ centre palindrome maximum length
- $d_{even}$ is even length palindrome with $d_{even}[i]$ = $i_{th}$ and $(i+1)_{th}$ mid centre palindrome maximum length
- My *implementations* below

```cpp
vector<vector<int>> manacher(const string &s) {
    if (s.empty())
        return {{}, {}};
    string t = "@";
    for (auto c : s) {
        t += string("#") + c;
    }
    t += "#$";

    const int n = t.size();
    vector<int> p(n, 0);
    for (int i = 1, l = 0, r = 0; i < n-1; i++) {
        if (i < r) {
            p[i] = min(r - i, p[l + (r - i)]);
        }
        while (t[i - p[i] - 1] == t[i + p[i] + 1]) {
            p[i]++;
        }

        if (i + p[i] > r) {
            l = i - p[i];
            r = i + p[i];
        }
    }

    const int N = s.size();
    vector<vector<int>> ans(2, vector<int>(N, 0));
    for (int i = 0; i < N; i++) {
        // in index calculation, 2 is extra due to "@#" at the starting point
        ans[0][i] = p[2 * i + 2]; // odd
        ans[1][i] = p[2 * i + 3]; // even
    }

    return ans;
}
```
- *Use case*
```cpp
void solve() {
    string s;
    cin >> s;

    vector<vector<int>> ans = manacher(s);

    cout << "Odd manacher vector: " << el;
    for (size_t i = 0; i < s.size(); i++) {
        cout << i << " : " << ans[0][i] << el;
    }

    cout << "even manacher vector: " << el;
    for (size_t i = 0; i < s.size(); i++) {
        cout << i << " : " << ans[1][i] << el;
    }

    return;
}
```

- *test case*
- input: `abcbcba`
- $d_{odd}$ = [1,1,3,7,3,1,1]
- $d_{even}$ = [0,0,0,0,0,0,0]