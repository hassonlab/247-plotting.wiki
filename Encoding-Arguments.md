There are several scripts used for encoding plots in this repo. Each script produces different variants of encoding plotting, but they should share similar arguments when running `Makefile` commands

___
### Encoding Variants

- __`tfsplt_encoding.py`:__ For most encoding, each line corresponds to a label and a key. `keys` is usually comprehension and/or production, while `labels` can be whatever (for instance, embedding type). The encoding script has the ability to assign different line styles/colors based on `labels` or `keys`. It also has the ability to split horizontally or vertically by `labels` or `keys`.

- __`tfsplt_encoding-layers.py`:__ For encoding layers, `labels` is set to different layers automatically and line colors is automatically set to `labels`

- __`tfsplt_encoding-twosplit.py`:__ For some encoding, each line is tied to two labels and a key. For instance, `keys` will be comprehension and/or production, `labels1` will be embedding type (GloVe, GPT-2, Whisper), and `labels3` will be probable/improbable. In this case, we need the plot to be able to split horizontally and vertically.



___
### Formats
The encoding results folder is specified in the __`formats`__ argument. Each format is an encoding results folder.



Here is a full list of arguments used for encoding plots

- __`LAGS_PLT`__: lags to plot (should be the same as the data files from encoding)

```
# Common Values
LAGS_PLT := {-10000..10000..25} # lag10k-25
LAGS_PLT := {-2000..2000..25} # lag2k-25
LAGS_PLT := {-5000..5000..25} # lag5k-25
```
- __`LAGS_SHOW`__: lags to show in plot (lags that we want to plot, could be all or part of __`LAGS_PLT`__)
- __`X_VALS_SHOW`__: x-values for those lags we want to plot (should be the same length as __`LAGS_SHOW`__) \
  (for regular encoding, __`X_VALS_SHOW`__ should be the same as __`LAGS_SHOW`__) \
  (for concatenated lags, __`X_VALS_SHOW`__ might be different from __`LAGS_SHOW`__, for instance if we want to plot lags [-30k, -10k, -5k\~5k, 10k, 30k], a reasonable __`X_VALS_SHOW`__ could be [-7k,-6k, -5k~5k, 6k, 7k])
- __`LAG_TKS`__ *(optional)*: lag ticks (tick marks to show on the x-axis)
- __`LAT_TK_LABLS`__ *(optional)*: lag tick labels (tick mark lables to show on the x-axis) (should be the same length as __`LAG_TKS`__)

```
# Vanilla encoding
LAGS_SHOW := $(LAGS_PLT)
X_VALS_SHOW := $(LAGS_SHOW)
LAG_TKS := 
LAG_TK_LABLS :=
```
```
# Zoomed-in encoding (from -2s to 2s)
LAGS_SHOW := {-2000..2000..25}
X_VALS_SHOW := {-2000..2000..25}
LAG_TKS := 
LAG_TK_LABLS :=
```
```
# Plotting for type Quardra (four different concatenated lags for 247)
LAGS_PLT := {-300000..-150000..50000} -120000 -90000 {-60000..-20000..10000} {-10000..10000..25} {20000..60000..10000} 90000 120000 {150000..300000..50000}
LAGS_SHOW := $(LAGS_PLT)
X_VALS_SHOW := {-28000..-16000..2000} {-15000..-12000..1000} {-10000..10000..25} {12000..15000..1000} {16000..28000..2000}
LAG_TKS := --lag-ticks {-28..28..2}
LAG_TK_LABLS := --lag-tick-labels -300 -250 -200 -150 -120 -90 -60 -40 -20 {-10..10..2} 20 40 60 90 120 150 200 250 300
```
```
# Plotting for type Final (final plots for 247) 
LAGS_PLT := {-300000..-150000..50000} -120000 -90000 {-60000..-20000..10000} {-10000..10000..25} {20000..60000..10000} 90000 120000 {150000..300000..50000}
LAGS_SHOW := -300000 -60000 -30000 {-10000..10000..25} 30000 60000 300000
X_VALS_SHOW := -16000 -14000 -12000 {-10000..10000..25} 12000 14000 16000
LAG_TKS := --lag-ticks {-16..16..2}
LAG_TK_LABLS := --lag-tick-labels -300 -60 -30 {-10..10..2} 30 60 300
```

- __`PLT_PARAMS`__: Other plot parameters
  - __`--lc-by`__: Line color by (Choose what lines colors are decided by)(labels or keys)
  
  Note: if `--lc_by = labels`, order formats by: glove (blue), gpt2 (orange), bbot decoder (green), fourth label (red)
  - __`--ls-by`__: Line style by (Choose what line styles are decided by)(labels of keys)
  - __`--split`__ *(optional)*: Split Direction, if any (Choose how plots are split)(horizontal or vertical)
  - __`--split-by`__ *(optional)*: Split by, if any (Choose how lines are split into plots)(labels or keys)(Only effective when __`--split`__ is not empty)

```
# Podcast plots
PLT_PARAMS := --lc-by labels --ls-by keys # plot for just one key

# Usual 247 plots with prod/comp split
PLT_PARAMS := --lc-by labels --ls-by keys --split horizontal --split-by keys # plot for prod+comp
```

- __`Y_LIMIT`__: y-axis limits (ymin ymax)(for individual electrode plots)
```
Y_LIMIT := 0 0.3 # from -0.05 to 0.35
Y_LIMIT := 0 # automatically takes max and min from the encoding results
```
- __`FIG_SZ`__: figure size (width height)
```
FIG_SZ:= 15 6
FIG_SZ:= 18 6
```

- __`SIG_FN_DIR`__: significant electrode file directory
- __`SIG_FN`__: significant electrode files
  - When providing sig elec files, provide them in the (sid keys) combination order. For instance, if `sid = 625 676` and `keys = comp prod`, then sig elec files should be in this order: (625 comp) (625 prod) (676 comp) (676 prod)
  - The number of sig elec files should equal to # of sid * # of keys or 0
  - Leave __`SIG_FN`__ empty to plot all electrodes

```
# Google's newest sig test
SIG_FN_DIR := 'data/plotting/sig-elecs/20230510-tfs-sig-file'

# Plot all electrodes
SIG_FN := 

# glove sig list for four subjects
SIG_FN := --sig-elec-file tfs-sig-file-glove-625-comp.csv tfs-sig-file-glove-625-prod.csv tfs-sig-file-glove-676-comp.csv tfs-sig-file-glove-676-prod.csv tfs-sig-file-glove-7170-comp.csv tfs-sig-file-glove-7170-prod.csv tfs-sig-file-glove-798-comp.csv tfs-sig-file-glove-798-prod.csv
```
