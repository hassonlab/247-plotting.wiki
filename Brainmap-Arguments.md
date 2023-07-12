Here is a full list of arguments used for encoding plots:

___
### sid

The subject ids are specified as a list. For podcast, we use `777`. For 247, we can use any combinations of subject ids.

___
### keys

The keys are specified as a list. For podcast, we use `comp`. For 247, we use `comp` and/or `prod`.

___
### formats
The encoding results folders are specified as a list.

A typical format could look like this: `'data/encoding/tfs/kw-tfs-full-625-glove50-lag10k-25/*/*_%s.csv'`. Inside the encoding script, we will search for files with paths that fits this format. The format filepath can be either relative or absolute. The `%s` in the format is a placeholder, meaning we can replace them later in the script. Here, we usually replace them with `keys` (either `comp` or `prod`). So each format can represent two filepaths.

Sometimes, we can generalize each format to represent more filepaths by using more than one `%s`. For instance, a format like this: `data/encoding/tfs/kw-tfs-full-%s-glove50-lag10k-25/*/*_%s.csv` contains two `%s`, where the first one can be replaced by any `sid` and the second one by any `keys`.

___
### labels

The labels are specified as a list. The number of `labels` should be the same as the number of `formats`, where each label correspond to a format.

___
### Significant Electrodes

The significant electrodes are specified in the following two arguments. __`SIG_FN_DIR`__ represents the significant electrode file directory in a string, while __`SIG_FN`__ represents the significant electrode filename format in a list
 
- Leave `SIG_FN` empty to plot all electrodes
- When providing sig elec files, provide them in the (sid keys) combination order. For instance, if `sid = 625 676` and `keys = comp prod`, then sig elec files should be in this order: (625 comp) (625 prod) (676 comp) (676 prod)
  - Here, the number of sig elec files should equal to # of `sid` * # of `keys`
- Alternatively, generalize sig files by using `%s` as placeholders for subject ids
  - Here, the number of sig elec files should equal to # of `keys`


```
# Google's newest sig test
SIG_FN_DIR := 'data/plotting/sig-elecs/20230510-tfs-sig-file'

# Plot all electrodes
SIG_FN := 

# glove sig list for four subjects
SIG_FN := --sig-elec-file tfs-sig-file-glove-625-comp.csv tfs-sig-file-glove-625-prod.csv tfs-sig-file-glove-676-comp.csv tfs-sig-file-glove-676-prod.csv tfs-sig-file-glove-7170-comp.csv tfs-sig-file-glove-7170-prod.csv tfs-sig-file-glove-798-comp.csv tfs-sig-file-glove-798-prod.csv

# generalized glove sig list for four subjects
SIG_FN := --sig-elec-file tfs-sig-file-glove-%s-comp.csv tfs-sig-file-glove-%s-prod.csv

```

___
### Lags

Lags is specified in several arguments

- __`LAGS_PLT`__: lags to plot (should be the same as the number of lags for the encoding results in `formats`)

```
# Common Values
LAGS_PLT := {-10000..10000..25} # lag10k-25
LAGS_PLT := {-2000..2000..25} # lag2k-25
LAGS_PLT := {-5000..5000..25} # lag5k-25
```
- __`LAGS_SHOW`__: lags to show in plot (lags that we want to plot, could be all or part of __`LAGS_PLT`__)
- __`X_VALS_SHOW`__: x-values for those lags we want to plot (should be the same length as __`LAGS_SHOW`__) \
  - for regular encoding, __`X_VALS_SHOW`__ should be the same as __`LAGS_SHOW`__
  - for concatenated lags, __`X_VALS_SHOW`__ might be different from __`LAGS_SHOW`__, for instance if we want to plot lags [-30k, -10k, -5k\~5k, 10k, 30k], a reasonable __`X_VALS_SHOW`__ could be [-7k,-6k, -5k~5k, 6k, 7k]
- __`LAG_TKS`__ *(optional)*: lag ticks (tick marks to show on the x-axis)
- __`LAT_TK_LABLS`__ *(optional)*: lag tick labels (tick mark lables to show on the x-axis) (should be the same length as __`LAG_TKS`__)

Some examples below
```
# Regular encoding
LAGS_SHOW := $(LAGS_PLT)
X_VALS_SHOW := $(LAGS_SHOW)
LAG_TKS := 
LAG_TK_LABLS :=
```
```
# Zoomed-in encoding (from -2s to 2s)
LAGS_SHOW := {-2000..2000..25}
X_VALS_SHOW := $(LAGS_SHOW)
LAG_TKS := 
LAG_TK_LABLS :=