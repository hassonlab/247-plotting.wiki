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