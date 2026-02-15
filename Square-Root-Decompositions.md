# Square Root Decompositions
- For $n <= 10^5$ , block = 320 and $n <= 2*10^5$ , block = 450
- Operations need to Associative
- no need to Remove Operations
- We can store the complex data structure for every block wise
- Also We can update the points in $O(\sqrt{n})$ time complexity for every update
- Range Query in $O(\sqrt{n})$ TC for every query
- Also we can update Range using lazy value

```cpp
int bsqrt(int n){
	int l = 0, r = n, ans = n+1;
	while(l <= r){
		int mid = l + (r-l)/2;
		if(1ll*mid*mid >= n){
			ans =mid;
			r = mid-1;
		}else {
			l = mid+1;
		}
	}
	return ans;
}

void solve() { 
	int n, q;
	cin>>n>>q;

	vector<int> ar(n);
	for(int &e: ar) cin>>e;

	const int block = bsqrt(n);
	vector<ll> sq((n-1+block)/block, 0);
	for(int i = 0 ;i < n ; i++){
		sq[i/block] += ar[i];
	}


	int l ,r;
	while(q--){
		cin>>l>>r;
		l--, r--;
		ll ans = 0;
		for(int i = l ; i <= r;){
			if(i%block == 0 and (i+block-1) <= r){
				ans += sq[i/block];
				i += block;
			}else{
				ans += ar[i];
				i++;
			}
		}
		cout<<ans<<el;
	}

    
    return;
}

```