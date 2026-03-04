# Euclidean GCD Proof
- gcd(a, b) == gcd(b, a), because gcd operations is communicative operations
- gcd(a, b) == gcd(a-b, b), because if g == gcd(a, b) then g | (a-b)
- gcd(a,b) == gcd(a-b, b) == gcd(a-2*b, b) == ... == gcd(a%b, b) == gcd(b, a%b)
- as we know that $a \ge b$ then $a \\% b \le a/2$, so gcd time complexity $O(\log(n))$
```cpp
int gcd(int a, int b){
    if(b == 0){
        return a
    }
    return gcd(b, a%b)
}
```

- also in g++, there are `__gcd(a,b)` build in functions present 

# Extended Euclidean Algorithm to solve Equations a*X + b*Y = c
- g = gcd(a, b), and $c%g \ne 0$ then there are no solutions present
- $k = c/g$
- $x = X/k$
- $y = Y/k$
- now we can find the x, y value using extended euclidean algorithm
```cpp
void func(int a, int b, int &x, int &y){
	if(b == 0){
		x = 1;
		y = 0;
		return ;
	}

	int x1, y1;
	func(b, a%b, x1, y1);
	x = y1;
	y = x1 - y1*(a/b);
	return;
}
```
- how to use it, 
- $X = x*k$
- $Y = y*k$
- $X = (X+b) , Y = (Y-a)$
- $X = (X-b) , Y = (Y+a)$
```cpp
void solve() {
	int a, b, c;
	cin>>a>>b>>c;

	int g = __gcd(a,b);
	if(c%g != 0){
		cout<<"No answer possible";
		return;
	}

	int k = c/g;

	int x, y;
	func(a,b,x,y);

	x = k*x;
	y = k*y;

	for(int i = 0 ; i < 10 ; i++){
		cout<<x<<sp<<y<<el;
		// a*x + b*y = c => a*(x+b) + b*(y-a) = c
		x = x + b;
		y = y - a;
	}

	cout<<x<<sp<<y;

    return;
}
```
- test case
- input: `6 9 87`
- output: X , y values
```txt
-29 29
-20 23
-11 17
-2 11
7 5
16 -1
25 -7
34 -13
43 -19
52 -25
61 -31
```