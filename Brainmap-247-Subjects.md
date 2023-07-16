### Explanation

Script: __`tfsplt_brainmap_cat.py`__

Makefile target: __`plot-brainmap-subjects`__

___
### Example
Below is a full example of a Makefile target and its arguments. Here, we are plotting the glove encoding significant electrodes colored by their subject. We  use the default color gradient.
```
SIG_FN_DIR := 'data/plotting/sig-elecs/20230510-tfs-sig-file'
SIG_FN := --sig-elec-file tfs-sig-file-glove-%s-comp.csv tfs-sig-file-glove-%s-prod.csv
```
```
plot-brainmap-subjects:
	rm -f results/figures/*
	python scripts/tfsplt_brainmap_cat.py \
		--sid 625 676 7170 798 \
		--keys comp prod \
		--sig-elec-file-dir $(SIG_FN_DIR) \
		$(SIG_FN) \
		--outfile tfs_%s.png
```