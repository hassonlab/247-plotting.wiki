Brain map plots of `results/encoding`, usually with left hemisphere brain surface plots and electrodes on top. Electrodes are colored by an effect (can be both sequential or categorical). The effect can be separated into different colorbars.

There are two major ways to make brain map plots:
- First, we can run the `plot-brainmap` command from the Makefile. This command is quite similar to the encoding plot ones and even shares some arguments. Check more detailed explanations [here](). This serves as a quick option to test out and produce brain map drafts. It chooses default colorscale options based on the `effect` argument.
  - For max or mean correlation, the colorscale titled `correlation` goes from red (`rgb(255,0,0)`) to yellow (`rgb(255,255,0)`)
  - For max correlation differences, the colorscale titled `Δ corr pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `Δ corr neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values
  - For area under the curve differences, the colorscale titled `area pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `area neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values
