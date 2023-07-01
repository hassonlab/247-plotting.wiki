## Set up
For first time setting up, run `make link-data` in terminal. This will create folder structures as below:

```
247-plotting
│   Makefile
│   README.md
│
└───data
│   │
│   └───encoding
│   │     
│   └───pickling
│   │     
│   └───plotting
│   
└───old-scripts
│   
└───results
│   │
│   └───figures
│   
└───scripts
```

where `data/encoding` is linked to your `247-encoding/results/` and `data/pickling` is linked to your `247-pickling/results/`. `data/plotting` is copied from `/projects/HASSON/247/plotting/`

## Resync
When you need to resync data from projecst, run `make sync-data`, which will resync your `data/plotting` folder