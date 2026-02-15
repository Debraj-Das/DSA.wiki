# Basic Overview on Spare Table

- Support Operations: min, max, GCD
- Build TC $O(n*\log(n)) $
- Query TC $O(n) $
- No Update in Array Element (size of Array: n)

```cpp
void solve() { 
	int n, q;
	cin>>n>>q;

	vector<array<int,32>> ar(n);
	for(int i = 0 ; i< n ; i++){
		cin>>ar[i][0];
	}

	// precalculated the log_2 value
	vector<int> lg(n+1);
	lg[1] = 0;
	for(size_t i = 2; i < lg.size(); i++){
		lg[i] = lg[i/2] + 1;
	}

	// build the spare table
        constexpr int MLOG = 18;
	for(int j = 1; j < LMLOG; j++){
		for(int i = 0 ; i < n - (1<<j)+1; i++){
			ar[i][j] = min(ar[i][j-1], ar[i+(1<<(j-1))][j-1]);
		}
	}


	while(q--){
		int l, r;
		cin>>l>>r;
		l--, r--;
		int k = lg[r-l+1];	
		int ans = min(ar[l][k], ar[r - (1<<k)+1][k]);
		cout<<ans<<el;
	}

    
    return;
}
```
