Brain map plots of `results/encoding`, usually with left hemisphere brain surface plots and electrodes on top. Electrodes are colored by an effect (can be both sequential or categorical). The effect can be separated into different colorbars.

There are two major ways to make brain map plots:
- First, we can run the `plot-brainmap` command from the Makefile. This command is quite similar to the encoding plot ones and even shares some arguments. Check more detailed argument explanations [here](https://github.com/hassonlab/247-plotting/wiki/Brainmap-Arguments). This serves as a quick option to test out and produce brain map drafts for 247. It chooses default colorscale options based on the `effect` argument.
  - For max or mean correlation, the colorscale titled `correlation` goes from red (`rgb(255,0,0)`) to yellow (`rgb(255,255,0)`)
  - For max correlation differences, the colorscale titled `Δ corr pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `Δ corr neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values
  - For area under the curve differences, the colorscale titled `area pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `area neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values
- Second, we can call the brainmap functions from our own script. This offers more freedom as we can provide self-defined colorscales and effect value ranges. We can call two different functions `make_brainmap` and `plot_brainmap`. More explanations and examples in [tfsbrainmap.ipynb]()

Note:
For podcast results, use the second method. The podcast electrode coordinates are not implemented into the first method.
