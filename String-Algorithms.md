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
- lps[i] : s[0 1 ... i] longest proper suffix which is also a prefix. proper means suffix != s[0 1 ... i]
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
- input: abacabab
- lps array: 0 0 1 0 1 2 3 2

