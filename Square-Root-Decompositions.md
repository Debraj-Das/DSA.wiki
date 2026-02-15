# Square Root Decompositions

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
	vector<ll> sq(block, 0);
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