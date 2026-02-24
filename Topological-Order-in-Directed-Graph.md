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
- Using modified Depth-First Search(DFS)
```cpp
 
```