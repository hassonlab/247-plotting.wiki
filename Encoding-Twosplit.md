Script: __`tfsplt_encoding-twosplit.py`__

Makefile target: __`plot-encoding-twosplit`__

This is the plotting script for encoding results with two splits. It can plot different line colors, line styles, horizontal and vertical subplots.

When plotting encoding two-split, besides the usual arguments, you need to provide a list of `formats`, each would be a string representing a filepath. These formats would be the encoding results you want to plot. You also need to provide a list of `keys`. Each `key` should can contain three parts for different types of labeling.

For `--lc-by` and `--ls-by`, provide an integer, which is the index of the key. For instance, if you provide `--lc-by 0`, the encoding plot lines are colored by the first part of the `key`.

For `--split-hor` and `--split-ver`, provide an integer, which is the index of the key. For instance, if you provide `--split-hor 1`, the encoding plots are split horizontally by the second part of the `key`.

For `outfile`, provide the name of the pdf to store plotting results.

Below is a full example of a Makefile target and its arguments. Here, we are plotting the glove concatenation encoding results for all subjects. We split the plots horizontally by the second part of the key: comprehension and production, and vertically by the third part of the key: pca and no-pca. Lines are colored by different concatenation types and styled by comprehension and production.

```
# Arguments
LAGS_PLT := {-2000..2000..25} # lag10k-25
LAGS_SHOW := $(LAGS_PLT)
X_VALS_SHOW := $(LAGS_SHOW)
LAG_TKS := 
LAG_TK_LABLS :=
Y_LIMIT := 0
FIG_SZ:= 18 6
SIG_FN_DIR := 'data/plotting/sig-elecs/20230510-tfs-sig-file'
SIG_FN := --sig-elec-file tfs-sig-file-glove-625-comp.csv tfs-sig-file-glove-625-prod.csv tfs-sig-file-glove-676-comp.csv tfs-sig-file-glove-676-prod.csv tfs-sig-file-glove-7170-comp.csv tfs-sig-file-glove-7170-prod.csv tfs-sig-file-glove-798-comp.csv tfs-sig-file-glove-798-prod.csv
```
```
plot-encoding-twosplit:
	rm -f results/figures/*
	python scripts/tfsplt_encoding-twosplit.py \
		--sid 625 676 7170 798 \
		--formats \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-625-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-676-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-7170-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb2/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb3/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb4/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb2-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb3-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
			'data/encoding/tfs/stock-glove/kw-tfs-full-798-glove50-lag2k-25-all-concat-emb4-nopca/*/*_%s.csv' \
		--keys \
			'glove-n comp pca' \
			'glove-n prod pca' \
			'glove-n+1 comp pca' \
			'glove-n+1 prod pca' \
			'glove-n+2 comp pca' \
			'glove-n+2 prod pca' \
			'glove-n+3 comp pca' \
			'glove-n+3 prod pca' \
			'glove-n+4 comp pca' \
			'glove-n+4 prod pca' \
			'glove-n comp no-pca' \
			'glove-n prod no-pca' \
			'glove-n+1 comp no-pca' \
			'glove-n+1 prod no-pca' \
			'glove-n+2 comp no-pca' \
			'glove-n+2 prod no-pca' \
			'glove-n+3 comp no-pca' \
			'glove-n+3 prod no-pca' \
			'glove-n+4 comp no-pca' \
			'glove-n+4 prod no-pca' \
			'glove-n comp pca' \
			'glove-n prod pca' \
			'glove-n+1 comp pca' \
			'glove-n+1 prod pca' \
			'glove-n+2 comp pca' \
			'glove-n+2 prod pca' \
			'glove-n+3 comp pca' \
			'glove-n+3 prod pca' \
			'glove-n+4 comp pca' \
			'glove-n+4 prod pca' \
			'glove-n comp no-pca' \
			'glove-n prod no-pca' \
			'glove-n+1 comp no-pca' \
			'glove-n+1 prod no-pca' \
			'glove-n+2 comp no-pca' \
			'glove-n+2 prod no-pca' \
			'glove-n+3 comp no-pca' \
			'glove-n+3 prod no-pca' \
			'glove-n+4 comp no-pca' \
			'glove-n+4 prod no-pca' \
			'glove-n comp pca' \
			'glove-n prod pca' \
			'glove-n+1 comp pca' \
			'glove-n+1 prod pca' \
			'glove-n+2 comp pca' \
			'glove-n+2 prod pca' \
			'glove-n+3 comp pca' \
			'glove-n+3 prod pca' \
			'glove-n+4 comp pca' \
			'glove-n+4 prod pca' \
			'glove-n comp no-pca' \
			'glove-n prod no-pca' \
			'glove-n+1 comp no-pca' \
			'glove-n+1 prod no-pca' \
			'glove-n+2 comp no-pca' \
			'glove-n+2 prod no-pca' \
			'glove-n+3 comp no-pca' \
			'glove-n+3 prod no-pca' \
			'glove-n+4 comp no-pca' \
			'glove-n+4 prod no-pca' \
			'glove-n comp pca' \
			'glove-n prod pca' \
			'glove-n+1 comp pca' \
			'glove-n+1 prod pca' \
			'glove-n+2 comp pca' \
			'glove-n+2 prod pca' \
			'glove-n+3 comp pca' \
			'glove-n+3 prod pca' \
			'glove-n+4 comp pca' \
			'glove-n+4 prod pca' \
			'glove-n comp no-pca' \
			'glove-n prod no-pca' \
			'glove-n+1 comp no-pca' \
			'glove-n+1 prod no-pca' \
			'glove-n+2 comp no-pca' \
			'glove-n+2 prod no-pca' \
			'glove-n+3 comp no-pca' \
			'glove-n+3 prod no-pca' \
			'glove-n+4 comp no-pca' \
			'glove-n+4 prod no-pca' \
		--sig-elec-file-dir $(SIG_FN_DIR)\
		$(SIG_FN) \
		--fig-size $(FIG_SZ) \
		--lags-plot $(LAGS_PLT) \
		--lags-show $(LAGS_SHOW) \
		--x-vals-show $(X_VALS_SHOW) \
		$(LAG_TKS) \
		$(LG_TK_LABLS) \
		--y-vals-limit $(Y_LIMIT) \
		--lc-by 0 \
		--ls-by 1 \
		--split-hor 1 \
		--split-ver 2 \
		--outfile results/figures/tfs-glove-concat-twosplit.pdf
	rsync -av results/figures/ ~/tigress/247-encoding-results/
```