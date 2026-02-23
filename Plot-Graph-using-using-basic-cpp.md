# Plot Graph of any functions using Standard C++
- In C++, there are default basic Graph using popen function (library `<cstdio>`) also it present in `<bits/stdc++.h>`

```cpp
void plot_range(const double l, const double r, const size_t pts,
                const function<double(double)> func, const string title) {

    FILE *gnuplotPipe = popen("gnuplot -persistent", "w");
    if (!gnuplotPipe) {
        cerr << "Error opening Gnuplot pipe!" << endl;
        return;
    }

    fprintf(gnuplotPipe, "set title 'Plot of %s'\n", title.c_str());
    fprintf(gnuplotPipe, "set xlabel 'x-axis'\n");
    fprintf(gnuplotPipe, "set ylabel 'y-axis'\n");
    fprintf(gnuplotPipe, "set grid\n");
    fprintf(gnuplotPipe, "set zeroaxis\n");
    fprintf(gnuplotPipe, "set xrange [%f:%f]\n", l, r);
    fprintf(gnuplotPipe, "plot '-' with lines title '%s'\n", title.c_str());

    const double step = (r - l) / (pts - 1);
    for (size_t i = 0; i < pts; ++i) {
        fprintf(gnuplotPipe, "%f %f\n", l + i * step, func(l + i * step));
    }

    fprintf(gnuplotPipe, "e\n");
    fflush(gnuplotPipe);
    pclose(gnuplotPipe);
    return;
}

```


## How use the Plot Range Functions

```cpp
double xxcosx(double x) {
    return (x * x) * cos(x);
}

int main() {
    int l, r, pts;
    cin >> l >> r >> pts;

	string xxcosxtitle = "y = x*x*cos(x)";
    plot_range(l, r, pts, xxcosx, xxcosxtitle);

    return 0;
}

```

- For l = 0, r = 10 , pts = 1000, the output image
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/814b4f89-ec6f-4f50-bdbb-6f1dc0db5662" />

## Plot a standard Function, we can draw directly
```cpp
#include <iostream>
#include <string>
#include <cstdio> // For popen

using namespace std;

void plot_std(const double l, const double r, const string func){
    // Open a pipe to the gnuplot executable.
    // "-persistent" keeps the plot window open after the C++ program exits.
    FILE *gnuplotPipe = popen("gnuplot -persistent", "w");

    if (!gnuplotPipe) {
        std::cerr << "Error opening Gnuplot pipe!" << std::endl;
        return ;
    }

    // Send commands to Gnuplot
    // Note the '\n' at the end of each command is crucial
    fprintf(gnuplotPipe, "set title 'Sample Plot: y = %s'\n", func.c_str());
    fprintf(gnuplotPipe, "set xlabel 'x-axis'\n");
    fprintf(gnuplotPipe, "set ylabel 'y-axis'\n");
    fprintf(gnuplotPipe, "set grid\n");
	fprintf(gnuplotPipe, "set zeroaxis\n");
	fprintf(gnuplotPipe, "set xrange [%f:%f]\n", l, r);

    // Plot a function directly using Gnuplot's capabilities
    fprintf(gnuplotPipe, "plot %s with lines title '%s'\n", func.c_str(), func.c_str());

    fflush(gnuplotPipe); // Flush the buffer to send commands
    pclose(gnuplotPipe); // Close the pipe
}

int main() {
	plot_std(0, 20, "cos(x)");

    return 0;
}

```
- output Curve
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/2aff3216-a5cf-465a-a683-dc4c6146e5fb" />
