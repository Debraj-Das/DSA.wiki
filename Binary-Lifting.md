# Binary Lifting is a technique for finding next or parent $2^k$ element
- When I saying next, it can be previous element, like $k_{th}$ parent of a sequence or $k_{th}$ next of a sequence element.
- Binary lifting method we try to build a structure of $2^k$ next element of sequence using $o(n*\log (n)$ data structure.

## Binary Lifting on Tree for Finding $k_{th}$ ancestor
- [Company Quries 1](https://cses.fi/problemset/task/1687)
- In implementations, `par` is the binary lifting structure which size is (n+1)*20
- we can jump to $\large 2^{k}$ th parent of x using par[x][k] 
```cpp
void solve() {
	int n,q;
	cin>>n>>q;

	vector<array<int,20>> par(n+1);
	for(int i = 2 ; i <= n ; i++){
		cin>>par[i][0];
	}

	par[1][0] = -1;
	for(int j = 1; j < 20 ; j++){
		for(int i = 1; i <= n ; i++){
			int next = par[i][j-1];
			if(next == -1){
				par[i][j] = -1;
				continue;
			}
			par[i][j] = par[next][j-1];
		}
	}


	int x, k;
	while(q--){
		cin>>x>>k;
		for(int i = 19; i >= 0 ; i--){
			if((k>>i)&1){
				x = par[x][i];
				if(x == -1){
					break;
				}
			}
		}
		cout<<x<<el;
	}

    return;
}
```