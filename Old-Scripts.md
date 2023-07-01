
The __`old-scripts`__ folder contains previous plotting scripts that are not currently used.

- __`tfsemb_content-words.py`__: Plot histograms of content words based on predictions

- __`tfsemb_cosine-distance.py`__: Plots scatter plot for cosine distance between consecutive words

- __`tfsenc_0shot-sig-test.py`__: Script used for 0shot encoding plots with sig-test asterisks

- __`tfsenc_brain.py`__: Old script used to generate txts combining coordinate files and encoding results

- __`tfsenc_sig-test.py`__: Used for some experimental sig test using mixed gaussian

  Old Command:
```
# SP := 1

# sig-test:
# 	rm -f results/figures/*
# 	python scripts/sig_test.py \
# 		--sid 676 \
# 		--formats \
# 			'results/tfs/625-676/kw-tfs-full-676-glove50-lag10-25/kw-200ms-all-676/*_%s.csv' \
# 		--labels glove \
# 		--keys prod comp \
# 		--values $(LAGS) \
# 		$(SIG_FN) \
# 		--sig-percents $(SP)
```

- __`tfsenc_uriplots2.py`__: Used to aggregate results and generate some files for Uri's grant (2022-09)

- __`tfspkl_word-gap.py`__: Used to plot histograms of word length and word gap for whole datum/conversation based on the label pickle

- __`tfsplt_brainmap.m`__: Old Matlab brainmap code version 1 (one color bar)
- __`tfsplt_brainmap2.m`__: Old Matlab brainmap code version 2 (two color bars)
- __`tfsplt_brainmap3.m`__: Old Matlab brainmap code version 3

- __`tfsplt_encoding-eric.py`__: encoding script trying to replicate Eric's paper results, also contains old code for layer and context heatmaps for Harsha

  Old Command:
```
# HAS_CTX := --has-ctx
SIG_ELECS := --sig-elecs

CONDS := all correct incorrect
CONDS := all flip

plot_layers:
	rm -f results/figures/*
	python scripts/tfsplt_layer.py \
		--sid 625 \
		--layer-num 16 \
		--top-dir results/tfs/bbot-layers-625 \
		--modes comp prod \
		--conditions $(CONDS) \
		$(HAS_CTX) \
		$(SIG_ELECS) \
		--outfile results/figures/625-ericplots-bbot.pdf
```

- __`tfsplt_encoding-eric2.py`__: encoding script trying to replicate Eric's paper results, also contains Eric's brain area plots

- __`tfsplt_encoding-old.py`__: Old main encoding script. Had an option to order electrode by a sig-elec list if there is only one list
