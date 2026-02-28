# there are no default split function present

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

**example of use**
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