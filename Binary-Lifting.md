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

- GCD of value of nodes u to v path problem
```cpp
constexpr int N = 20, MAXN = 100005;
vector<array<int,N>> par(MAXN), dp(MAXN);
vector<int> val(MAXN), depth(MAXN);
vector<vector<int>> gr;

void dfs(int u, int pp, int dep){
	par[u][0] = pp;
	depth[u] = dep;
	dp[u][0] = val[u];
	for(int i = 1; i < N ; i++){
		par[u][i] = par[par[u][i-1]][i-1];
		dp[u][i] = __gcd(dp[u][i-1], dp[par[u][i-1]][i-1]);
	}

	for(int v: gr[u]){
		if(v == pp) continue;
		dfs(v, u, dep+1);
	}
}

int pathGcd(int u, int v){
	if(depth[u] < depth[v]){
		swap(u, v);
	}

	int ans = 0;
	for(int i = N-1; i >= 0 ; i--){
		if((depth[u] - depth[v])&(1<<i)){
			ans = __gcd(ans, dp[u][i]);
			u = par[u][i];
		}
	}

	if(u == v) return __gcd(ans, val[u]);
	for(int i = N-1; i >= 0 ; i--){
		if(par[v][i] != par[u][i]){
			ans = __gcd(ans, dp[v][i]);
			v = par[v][i];
			ans = __gcd(ans, dp[u][i]);
			u = par[u][i];
		}
	}
	ans = __gcd(ans, val[u]);
	ans = __gcd(ans, val[v]);
	return __gcd(ans, val[par[u][0]]);
}

void solve() {
	int n;
	cin>>n;

	val[0] = 0;
	for(int i = 1; i <= n ; i++){
		cin>>val[i];
	}
	gr.assign(n+1, vector<int>(0));
	for(int i = 1, u, v ; i< n ; i++){
		cin>>u>>v;
		gr[u].push_back(v);
		gr[v].push_back(u);
	}

	// tree is 1 based and 0 is parent of 1 (imaginary)
	fill(par[0].begin(), par[0].end(), 0);
	fill(dp[0].begin(), dp[0].end(), 0);
	depth[0] = 0;
	dfs(1, 0, 1);

	int q, u, v;
	cin>>q;
	while(q--){
		cin>>u>>v;
		cout<<pathGcd(u,v)<<el;
	}
    return;
}
```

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
