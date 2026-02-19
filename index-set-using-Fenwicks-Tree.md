# Index set using Fenwicks tree and bineary lifting concepts
- insert and erase in $O(\log({n}))$
- find_by_order and order_of_key in $O(\log({n}))$
- element of set can be n $\le 10^6$

```cpp
struct iset {
  private:
    int n;
    int sz;
    vector<long long> tr;
    vector<int> ar;
    void update(int k, int v) {
        for (; k <= n; k += (k & -k)) {
            tr[k] += v;
        }
    }
    long long sum(int k) {
        long long s = 0;
        for (; k > 0; k -= (k & -k)) {
            s += tr[k];
        }
        return s;
    }

  public:
    iset(int _n = 1000000) : n(_n) {
        sz = 0;
        tr.assign(n + 1, 0LL);
        ar.assign(n + 1, 0);
    }
    int size() { return sz; }
    int capacity() { return n; }
    void insert(int x) {
        if (ar[x] > 0)
            return;
        update(x, 1);
        ar[x]++;
        sz++;
    }
    void erase(int x) {
        if (ar[x] < 1)
            return;
        update(x, -1);
        ar[x]--;
        sz--;
    }
    int find_by_order(int id) {
        if (id < 0 or id > sz) {
            return -1;
        }
		int p = 0, sum = 0;
		for(int i = (1<<31); i > 0; i >>= 1){
			int np = p + i;
			if(np <= n and sum + tr[np] < id){
				p = np;
				sum += tr[np];
			}
		}
        return p+1;
    }

    int order_of_key(int x) {
        if (x > n)
            return -1;
        return sum(x);
    }
};
```