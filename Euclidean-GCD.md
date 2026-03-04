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
- $X = (X+b/g) , Y = (Y-a/g)$
- $X = (X-b/g) , Y = (Y+a/g)$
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

	for(int i = 0 ; i < 20 ; i++){
		cout<<x<<sp<<y<<el;
		// a*x + b*y = c => a*(x+b/g) + b*(y-a/g) = c
		x = x + b/g;
		y = y - a/g;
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
-26 27
-23 25
-20 23
-17 21
-14 19
-11 17
-8 15
-5 13
-2 11
1 9
4 7
7 5
10 3
13 1
16 -1
19 -3
22 -5
25 -7
28 -9
31 -11
```