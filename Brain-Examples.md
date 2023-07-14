Here we provide several examples of brainmap plots using the __default__ or __customized__ method

- __Default__: Run the `plot-brainmap` command from the Makefile. This serves as a quick and easy option to test out and produce brain map drafts for 247. It chooses default colorscale options based on the `effect` argument.
  - For max or mean correlation, the colorscale titled `correlation` goes from red (`rgb(255,0,0)`) to yellow (`rgb(255,255,0)`)
  - For max correlation differences, the colorscale titled `Δ corr pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `Δ corr neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values
  - For area under the curve differences, the colorscale titled `area pos` goes from light red(`rgb(255,248,240)`) to red(`rgb(255,0,0)`) for positive values, the colorscale titled `area neg` goes from blue(`rgb(0,0,255)`) to light blue(`rgb(240,248,255)`) for negative values

- __Customized__: Call the brainmap functions from our own script. This offers more freedom as we can provide self-defined colorscales and effect value ranges. However, we will have to write our own code for aggregating encoding results. We can call two different functions `make_brainmap` (higher level) and `plot_brainmap` (lower level). More explanations and examples in [tfsbrainmap.ipynb]()

Note:
For podcast results, use `plot_brainmap` from the customized method. The podcast electrode coordinates are not implemented into the first method.