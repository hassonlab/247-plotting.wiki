
The __`scripts`__ folder contains scripts and notebooks used to produce plots.

#### Plotting Related Scripts
- `tfsemb_class.py`: embedding classification and t-SNE on Phonemes, Place/Manner of Articulation, and Part of Speech (used mainly for Whisper Paper)
- `tfsenc_concat.py`: concatenating encoding results for different lags. Tied with the `concat-lags` command in Makefile

___
#### Paper Notebooks
- `tfspaper_whisper_method.ipynb`: whisper paper method figure (tentative)
- `tfspaper_whisper.ipynb`: whisper paper figures

___
#### Plotting Scripts (core scripts bolded)
- __`tfsplt_brainmap.py`__: brainmap script
- __`tfsplt_brainmap_cat.py`__: brainmap script
- `tfsplt_colors-test.ipynb`: testing colors for encoding plots
- __`tfsplt_encoding-layers.py`__: encoding script variant (two splits)
- `tfsplt_encoding-twosplit.py`: encoding script variant (layers with colorbar) (max correlation across layers)
- __`tfsplt_encoding.py`__: main encoding script
- __`tfsplt_utils.py`__: utils for color and pickle loading/saving