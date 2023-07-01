If you want to test out the plotting scripts without necessarily having encoding results, we have some demo encoding results set up in `/projects/HASSON/247/ken-encoding/demo/`, all you need to do is to sync them to your `data/encoding/tfs/` by putting this following command in the `Makefile`:

```
# copy demo data
link-demo:
	mkdir -p data/encoding/tfs
	rsync -rav /projects/HASSON/247/ken-encoding/demo/* data/encoding/tfs/
```

and running `make link-demo` in the terminal. It might take a while as there are quite a lot of results used for demo.