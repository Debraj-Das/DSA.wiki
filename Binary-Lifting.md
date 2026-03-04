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
- Another Example: [company Queries II](https://cses.fi/problemset/task/1688)

## Binary Lifting on Successor Graph
- In this type graph, the out-degree of each node is 1, i.e., exactly one edge starts at each node
- Successor graphs are sometimes called functional graphs
- [Plant Queries I](https://cses.fi/problemset/task/1750)

```cpp
void solve() {
    int n, q;
    cin >> n >> q;
 
    const int N = 31;
    vector<vector<int>> suc(N, vector<int>(n + 1));
    for (int i = 1; i <= n; i++) {
        cin >> suc[0][i];
    }
 
    for (int i = 1; i < N; i++) {
        for (int j = 1; j <= n; j++) {
            suc[i][j] = suc[i - 1][suc[i - 1][j]];
        }
    }
 
    int x, k;
    while (q--) {
        cin >> x >> k;
        for (int i = N - 1; i >= 0; i--) {
            if (k & (1 << i)) {
                x = suc[i][x];
            }
        }
        cout << x << el;
    }
 
    return;
}
```
- Another Example: [Plant Queries II](https://cses.fi/problemset/task/1160)
