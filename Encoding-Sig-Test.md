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