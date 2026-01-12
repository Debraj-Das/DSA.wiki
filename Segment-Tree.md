# range sum with point update template

## Initiated tree: *zero based index*
```cpp
const int N = 100010;
long long t[4 * N];

void build(int id, int l, int r, vector<int> &ar) {
   if (l == r) {
      t[id] = ar[l];
      return;
   }

   int mid = l + (r - l) / 2;
   build(2 * id, l, mid, ar);
   build(2 * id + 1, mid + 1, r, ar);
   // merge the two child to parent logic (for sum I add two)
   t[id] = t[2 * id] + t[2 * id + 1];
}

```

## Update the pos: change the value of pos to val
```cpp
void update(int id, int l, int r, int pos, int val) {
   if (pos < l or pos > r) return;
   if (l == r) {
      t[id] = val;
      return;
   }

   int mid = l + (r - l) / 2;
   update(2 * id, l, mid, pos, val);
   update(2 * id + 1, mid + 1, r, pos, val);
   // merge logic
   t[id] = t[2 * id] + t[2 * id + 1];
}
```

## query the value of array to lq to rq (included)
```cpp
int query(int id, int l, int r, int lq, int rq) {
   if (lq > r or rq < l) return 0;  // no range value, for sum I take as 0
   if (lq <= l and r <= rq) return t[id];  // whole range into answer;
   int mid = l + (r - l) / 2;
   return query(2 * id, l, mid, lq, rq) + query(2 * id + 1, mid + 1, r, lq, rq);
}
```  


# Shorter implementations
```cpp
/*
  Zero-indexed max-tree. 
  Bounds are inclusive to the left 
  and exclusive to the right [l, r).
  Can be changed by modifying T, f and unit.
*/
struct Tree {
    typedef int T;
    static constexpr T unit = INT_MIN;
    T f(T a, T b) { return max(a, b); }  // (any associative fn)
    
    vector<T> s;
    int n;
    Tree(int n = 0, T def = unit) : s(2 * n, def), n(n) {}
    void update(int pos, T val) {
        for (s[pos += n] = val; pos /= 2;)
            s[pos] = f(s[pos * 2], s[pos * 2 + 1]);
    }
    
    T query(int b, int e) {  // query [b, e)
        T ra = unit, rb = unit;
        for (b += n, e += n; b < e; b /= 2, e /= 2) {
            if (b % 2) ra = f(ra, s[b++]);
            if (e % 2) rb = f(s[--e], rb);
        }
        return f(ra, rb);
    }
};
```