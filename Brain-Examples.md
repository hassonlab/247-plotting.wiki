Here we provide several examples of brainmap plots using the __default__ or __customized__ method

- __Default__: Run the `plot-brainmap` command from the Makefile. This serves as a quick and easy option to test out and produce brain map drafts for 247. It chooses default colorscale options based on the `effect` argument.
  - Default Colors
    - "#ff0000" or "255,0,0" ![color](https://placehold.co/15x15/ff0000/ff0000.png) 
    - "#ffff00" or "255,255,0" ![color](https://placehold.co/15x15/ffff00/ffff00.png)
    - "#0000ff" or "0,0,255" ![color](https://placehold.co/15x15/0000ff/0000ff.png) 
    - "#fff8f0" or "255,248,250" ![color](https://placehold.co/15x15/fff8f0/fff8f0.png)
    - "#f0f8ff" or "240,248,255" ![color](https://placehold.co/15x15/f0f8ff/f0f8ff.png)
 
  - For max or mean correlation, the colorscale titled `correlation` goes from ![color](https://placehold.co/15x15/ff0000/ff0000.png) to ![color](https://placehold.co/15x15/ffff00/ffff00.png)
  - For max correlation differences, the colorscale titled `Δ corr pos` goes from ![color](https://placehold.co/15x15/fff8f0/fff8f0.png) to ![color](https://placehold.co/15x15/ff0000/ff0000.png) for positive values, the colorscale titled `Δ corr neg` goes from ![color](https://placehold.co/15x15/0000ff/0000ff.png) to ![color](https://placehold.co/15x15/f0f8ff/f0f8ff.png) for negative values
  - For area under the curve differences, the colorscale titled `area pos` goes from ![color](https://placehold.co/15x15/fff8f0/fff8f0.png) to ![color](https://placehold.co/15x15/ff0000/ff0000.png) for positive values, the colorscale titled `area neg` goes from ![color](https://placehold.co/15x15/0000ff/0000ff.png) to ![color](https://placehold.co/15x15/f0f8ff/f0f8ff.png) for negative values

- __Customized__: Call the brainmap functions from our own script. This offers more freedom as we can provide self-defined colorscales and effect value ranges. However, we will have to write our own code for aggregating encoding results. We can call two different functions `make_brainmap` (higher level) and `plot_brainmap` (lower level). More explanations and examples in [tfsbrainmap.ipynb]()

Note:
For podcast results, use `plot_brainmap` from the customized method. The podcast electrode coordinates are not implemented into the first method.