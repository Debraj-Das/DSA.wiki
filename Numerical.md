# Infix to Postfix Conversion with O(n) Shunting-yard Algorithm
Shunting-yard algorithm has similar flavor with Bracket (Parenthesis) Matching discussed
earlier and Postfix Calculator. The algorithm also uses a stack, which is initially empty. We
read the expression from left to right, one token at a time. If we encounter an operand,
we will immediately output it. If we encounter an open bracket, we will push it to the
stack. If we encounter a close bracket, we will output the topmost items of the stack until
we encounter an open bracket (but we do not output the open bracket). If we encounter an
operator, we will keep outputting and then popping the topmost item of the stack if it has
greater than or equal precedence with this operator, or until we encounter an open bracket,
then push this operator to the stack. At the end, we will keep outputting and then popping
the topmost item of the stack until the stack is empty.
As each of the n tokens is only processed once and all stack operations are O(1), this
Shunting-yard algorithm runs in O(n).

```cpp
int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return -1;
}

string infixToPostfix(string s) {
    stack<char> st;
    string result;

    for (char c : s) {
        // 1. If operand, add to result
        if ((c >= 'a' and c <= 'z') or (c >= 'A' and c <= 'Z') or
            (c >= '0' and c <= '9')) {
            result += c;
        }
        // 2. If '(', push to stack
        else if (c == '(') {
            st.push(c);
        }
        // 3. If ')', pop and output until '(' is found
        else if (c == ')') {
            while (st.size() and st.top() != '(') {
                result += st.top();
                st.pop();
            }
            if (st.size()) st.pop();  // Pop the '('
        }
        // 4. If operator, manage precedence
        else {
            while (st.size() and precedence(c) <= precedence(st.top())) {
                result += st.top();
                st.pop();
            }
            st.push(c);
        }
    }

    // 5. Pop all remaining operators from the stack
    while (st.size()) {
        result += st.top();
        st.pop();
    }

    return result;
}
```