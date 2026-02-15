# Ceil Square Root find of a integer(n)
- no need of floating number operations, so no floating number inaccuracy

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
```