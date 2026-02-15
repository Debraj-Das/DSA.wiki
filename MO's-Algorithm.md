# Mo's Algorithm
- TC $O((Q+N)*\sqrt{N})$
- SC $O(N)$
- Offline Range Queries
- No need Associative Operations
- Need Support push_front, push_back, pop_front, pop_back operations

```cpp
constexpr int block_size = 1000; // block size of Mo's algorithm

vector<ll> ar;

struct Query {
    int l, r, idx;
    bool operator<(const Query &ot) const {
        return make_pair(l / block_size, r) <
               make_pair(ot.l / block_size, ot.r);
    }
};

struct Op {
    using T = ll;
    ll sum;

    Op() { sum = 0; }

    void push_front(T a) {
        sum += ar[a];
        return;
    }

    void push_back(T a) {
        sum += ar[a];
        return;
    }

    void pop_back(int id) {
        sum -= ar[id];
        return;
    }

    void pop_front(int id) {
        sum -= ar[id];
        return;
    }

    T getAns() { return sum; }
};

vector<ll> mo_s_algorithm(vector<Query> &qu) {
    vector<ll> ans(qu.size());
    sort(qu.begin(), qu.end());

    Op st;
    int l = 0, r = -1;
    for (Query &q : qu) {
        while (l > q.l) {
            l--;
            st.push_front(l);
        }
        while (r < q.r) {
            r++;
            st.push_back(r);
        }

        while (l < q.l) {
            st.pop_front(l);
            l++;
        }
        while (r > q.r) {
            st.pop_back(r);
            r--;
        }

        ans[q.idx] = st.getAns();
    }
    return ans;
}

```