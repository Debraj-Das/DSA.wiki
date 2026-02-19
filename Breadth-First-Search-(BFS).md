# Template for Breadth First Search of Unweighted bi-directions graph

```cpp
void dfs(int u, vector<bool> &vis,const vector<vector<int>> &gr){
	vis[u] = true;
	for(int v: gr[u]){
		if(vis[v]) continue; // if previous it visited then no need to visited again
		// code for algo to unvisited node
		dfs(v, vis, gr);
	}

	// after visited all the child of node u
}

void solve() {
	int n, m; // n: number of node and m: number of Edges
	cin>>n>>m;

	vector<vector<int>> gr(n); // Here assumsed that node id: 0, 1, ..., n-1
	for(int i = 0 , x, y ; i < m ; i++){
		cin>>x>>y;
		gr[x].push_back(y);  // (x -> y)
		gr[y].push_back(x); // if bidirections of edges, (y -> x)
	}

	vector<bool> vis(n, false); // use this vector to track the visited node
	dfs(0, vis, gr);

    return;
}
```