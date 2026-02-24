# On DAG, we can use Topological Order to applied Dynamic Programming to calculated the answer
- Find the number of different path from Given source node to dist node
- Find the longest or shortest path find in DAG
- What is the maximum or minimum number of edges in a path?
- Which nodes certainly present in any path?


## Find the number of different path from Given source node to dist node
- Find the topological order
- then calculated path(x) : which represent different path from source
- path[source] = 1, path[other] = 0 (init)
- process the node topological order and path[v] = $\large\sum_{u \in \text{predecessors}(v)}$ path[u] are the all parent of v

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


	int source , dist;
	cin>>source>>dist;

	vector<int> path(n+1, 0);
	path[source] = 1;

	for(int &u: order){
		/* cout<<"node : "<<u<<" : "; */
		for(int &v: rev[u]){
			/* cout<<v<<sp; */
			path[u] += path[v];
		}
		/* cout<<el; */
	}


	cout<<path[dist];

	/* for(int i = 1; i <= n ; i++){ */
	/* 	cout<<i << " : " << path[i]<<el; */
	/* } */

    return;
}
```