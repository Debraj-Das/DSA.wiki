# There are Basic Two Algorithm for Finding Topological Order
- taking in degree zero node and Process
```cpp
void solve() {
	int n, m;
	cin>>n>>m;

	vector<vector<int>> gr(n+1), rev(n+1);
	vector<int> ind(n+1, 0);
	for(int i = 0 , x, y ; i < m ; i++){
		cin>>x>>y;
		gr[x].push_back(y);
		rev[y].push_back(x);
		ind[y]++;
	}

	queue<int> pq;
	for(int i = 1 ; i <= n ; i++){
		if(ind[i] == 0){
			pq.push(i);
		}
	}

	vector<int> order;
	while(pq.size()){
		int u = pq.front();
		pq.pop();
		order.push_back(u);
		for(int v: gr[u]){
			ind[v]--;
			if(ind[v] == 0){
				pq.push(v);
			}
		}
	}

	if((int)order.size() != n){
		cout<<"Cycle Present in Graph, so topological ordering not possible";
		return;
	}


	for(int &u: order){
		cout<<u<<' ';
	}

	

    return;
}

```

> For get lexicographical order in Topological ordering use `priority_queue<int, vector<int>, greater<int>>` means `Min Heap` instead of `queue` data structure to zero in degree nodes

- Using modified Depth-First Search(DFS)
```cpp
 bool dfs(int u, vector<vector<int>> &gr, vector<int> &vis, vector<int> &order){
	vis[u] = 1;
	for(int v: gr[u]){
		if(vis[v] == 1) return false;
		if(vis[v] == 2) continue;
		if(!dfs(v, gr, vis, order)){
			return false;
		}
	}

	order.push_back(u);
	vis[u] = 2;
	return true;
}

void solve() {
	int n, m;
	cin>>n>>m;

	vector<vector<int>> gr(n+1);
	for(int i = 0 , u, v; i < m ; i++){
		cin>>u>>v;
		gr[u].push_back(v);
	}

	vector<int> vis(n+1, 0);
	vector<int> order;

	for(int i = 1; i <= n ; i++){
		if(vis[i]) continue;
		if(!dfs(i, gr, vis, order)){
			cout<<"Cycle Present in Graph, so topological ordering not possible";
			return;
		}
	}

        // we get the order in reverse order after dfs
	reverse(order.begin(), order.end());

	for(int &u: order){
		cout<<u<<' ';
	}

    return;
}

```