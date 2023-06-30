Script: __`tfsplt_encoding-layers.py`__

Makefile target: __`plot-encoding-layers`__

This is the plotting script for layer encoding results. It can plot different line colors, line styles, horizontal __or__ vertical subplots. Given a datum, it also can plot averaged heatmaps (x is lags and y is layers), averaged scatter plot (x is layers and y is averaged max correlation), and scatter plot (x is lags and argmax per electrode, while y is layers)

When plotting encoding layers, besides the usual arguments, you need to provide a list of `formats`, each would be a string representing a filepath. These formats would be the encoding results you want to plot. You also need to provide a list of `labels`. For the layer plotting, you don't need to provide each layer as `format` and `label`. Instead, just provide the general `format` for each patient` and the list of layers.

For `color`, provide a colormap to use. Default is 'viridis'.

For `keys`, we usually provide `comp` for podcast and `comp prod` for 247.

For `outfile`, provide the name of the pdf to store plotting results.

Below is a full example of a Makefile target and its arguments. Here, we are plotting the whisper-medium.en encoding results for all layers of encoder. We split into subplots by `keys` (comprehension and production). Lines are colored by layers and styled by `keys`

```
# Arguments
LAGS_PLT := {-5000..5000..25} # lag10k-25
LAGS_SHOW := {-2000..2000..25}
X_VALS_SHOW := {-2000..2000..25}
LAG_TKS := 
LAG_TK_LABLS :=
Y_LIMIT := 0
FIG_SZ:= 18 6
SIG_FN_DIR := 'data/plotting/sig-elecs/20230413-whisper-paper'
SIG_FN := --sig-elec-file tfs-sig-file-625-whisper-en-last-0.01-comp.csv tfs-sig-file-625-whisper-en-last-0.01-prod.csv tfs-sig-file-676-whisper-en-last-0.01-comp.csv tfs-sig-file-676-whisper-en-last-0.01-prod.csv tfs-sig-file-7170-whisper-en-last-0.01-comp.csv tfs-sig-file-7170-whisper-en-last-0.01-prod.csv tfs-sig-file-798-whisper-en-last-0.01-comp.csv tfs-sig-file-798-whisper-en-last-0.01-prod.csv

```
```
plot-encoding-layers:
	rm -f results/figures/*
	python scripts/tfsplt_encoding-layers.py \
		--sid 625 676 7170 798 \
		--formats \
			'data/encoding/tfs/20230520-whisper-medium/kw-tfs-full-625-whisper-medium.en-encoder-lag5k-25-all-%s/*/*_%s.csv' \
			'data/encoding/tfs/20230520-whisper-medium/kw-tfs-full-676-whisper-medium.en-encoder-lag5k-25-all-%s/*/*_%s.csv' \
			'data/encoding/tfs/20230520-whisper-medium/kw-tfs-full-7170-whisper-medium.en-encoder-lag5k-25-all-%s/*/*_%s.csv' \
			'data/encoding/tfs/20230520-whisper-medium/kw-tfs-full-798-whisper-medium.en-encoder-lag5k-25-all-%s/*/*_%s.csv' \
		--labels $(shell seq 0 24) \
		--colors viridis \
		--keys comp prod \
		--sig-elec-file-dir $(SIG_FN_DIR)\
		$(SIG_FN) \
		--fig-size $(FIG_SZ) \
		--lags-plot $(LAGS_PLT) \
		--lags-show $(LAGS_SHOW) \
		--x-vals-show $(X_VALS_SHOW) \
		$(LAG_TKS) \
		$(LAG_TK_LABLS) \
		--y-vals-limit $(Y_LIMIT) \
		--outfile results/figures/tfs-whisper-encoder-layers-2s.pdf
	rsync -av results/figures/ ~/tigress/247-encoding-results/
```



