Policy-Based Data Structures (pbds), C++ only
The gnu g++ compiler also supports policy-based data structures (pbds) that are not part
of the C++ standard library (hence their relative obscurity compared to the more popular
STL). The one that we will use to solve the selection and ranking problems easily. We will
explain this library solution using an example code:
```cpp
#include <bits/stdc++.h>
using namespace std;

#include <bits/extc++.h>   // pbds
using namespace __gnu_pbds;
typedef tree<int, null_type, less<int>, rb_tree_tag, tree_order_statistics_node_update> ost;

// use as map replace the null_type to value type and use like map with order static property. 

int main() {
    int n = 9;
    int A[] = {2, 4, 7, 10, 15, 23, 50, 65, 71};
    ost tree;
    for (int i = 0; i < n; ++i) tree.insert(A[i]);
    // O(log n) select
    cout << *tree.find_by_order(0) << "\n";
    cout << *tree.find_by_order(n - 1) << "\n";
    cout << *tree.find_by_order(4) << "\n";
    // O(log n) rank
    cout << tree.order_of_key(2) << "\n";
    cout << tree.order_of_key(71) << "\n";
    cout << tree.order_of_key(15) << "\n";
    return 0;
}
```