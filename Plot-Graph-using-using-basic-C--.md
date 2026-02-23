# In C++, there are default basic Graph Plot System Present

```cpp
void plot_range(const double l, const double r, const int pts,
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

