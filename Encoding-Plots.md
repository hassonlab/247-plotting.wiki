Encoding plots are lines plots of `results/encoding`, usually with lags (s) on the x-axis and correlation per lag on the y-axis. For each plot, we need to provide the encoding results folder, significant electrode list, the lags to plot, and other plotting parameters.

The encoding results folder is specified in the __`formats`__ argument.

- __`tfsplt_encoding.py`:__ For most encoding, each format corresponds to a label and a key. `keys` is usually comprehension and/or production, while `labels` can be whatever (for instance, embedding type). The encoding script has the ability to assign different line styles/colors based on `labels` or `keys`. It also has the ability to split horizontally or vertically by `labels` or `keys`.

- __`tfsplt_encoding-layers.py`:__ For encoding layers, `labels` is set to different layers automatically

- __`tfsplt_encoding-twosplit.py`:__ For some encoding, each format is tied to two labels and a key. For instance, `keys` will be comprehension and/or production, `labels1` will be embedding type (GloVe, GPT-2, Whisper), and `labels3` will be probable/improbable. In this case, we need the plot to be able to split horizontally and vertically.
