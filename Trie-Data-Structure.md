# Trie Data structure of Latin Small Alphabet letter
- In Trie DS, I store Node structure. so only update the `ALPHABET_SIZE` value and `chartoIndex`  and `member` variable and function depend on Tries node needed.
- Node Implement below
```cpp
struct Node {
    constexpr static int ALPHABET_SIZE = 26;
    Node *child[ALPHABET_SIZE];
    int prefix;
    int count;
    string wend;

    Node() {
        prefix = 0;
        count = 0;
        wend = "";
        for (int i = 0; i < ALPHABET_SIZE; i++) {
            child[i] = nullptr;
        }
    }

    static int chartoIndex(char c) { return c - 'a'; }
};
```

- Trie structure implementations below
```cpp
struct Trie {
    Node *root;
    int noOfWords;
    Trie() { root = new Node; }

    void insert(const string &s) {
        Node *cur = root;
        noOfWords++;
        for (size_t i = 0; i < s.size(); i++) {
            cur->prefix++;
            int x = Node::chartoIndex(s.at(i));
            if (cur->child[x] == nullptr) {
                cur->child[x] = new Node;
            }
            cur = cur->child[x];
        }
        cur->wend = s;
        cur->count++;
    }

    bool find(const string &s) const {
        Node *cur = root;
        for (size_t i = 0; i < s.size(); i++) {
            int x = Node::chartoIndex(s.at(i));
            if (cur->child[x] == nullptr) {
                return false;
            }
            cur = cur->child[x];
        }
        return (cur->count > 0);
    }

    void erase(const string &s) {
        if (find(s) == false)
            return;
        Node *cur = root;
        noOfWords--;
        for (size_t i = 0; i < s.size(); i++) {
            cur->prefix--;
            int x = Node::chartoIndex(s.at(i));
            cur = cur->child[x];
        }
        cur->count--;
        return;
    }
    void clearHelper(Node *cur) {
        if (cur == nullptr)
            return;

        for (int i = 0; i < Node::ALPHABET_SIZE; i++) {
            if (cur->child[i] != nullptr) {
                clearHelper(cur->child[i]);
            }
        }
        delete cur; 
    }
    void clear() {
        clearHelper(root);
        root = new Node(); 
        noOfWords = 0;
    }

    ~Trie() { clearHelper(root); }
};
```

- *use case*
```cpp
void solve() {
    Trie node;

    int q;
    cin >> q;

    int t;
    string s;
    while (q--) {
        cin >> t >> s;
        if (t == 1) {
            node.insert(s);
        } else if (t == 2) {
            node.erase(s);
        } else {
            cout << (node.find(s) ? "True" : "False") << el;
        }
    }

    return;
}
```

- Test case
- input: first line test case, second line query number, 1: insert, 2: erase, 3: find $\Rightarrow$ return true/false
```txt
1
8
1 aac
1 acd
1 bdc
3 aac
2 aac
2 bdc
3 aac
3 acd
```
- output:
```txt
True
False
True
```
