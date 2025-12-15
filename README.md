# Writing

Full specification for `paper.md` is [here](https://joss.readthedocs.io/en/latest/paper.html#author-names).

Local pdf compilation instructions are [here](https://joss.readthedocs.io/en/latest/paper.html#locally), and roughly are:

```bash
docker run --rm \
    --volume $PWD/paper:/data \
    --user $(id -u):$(id -g) \
    --env JOURNAL=joss \
    openjournals/inara
```

## Figures
If you want to add a figure, please do that via adding it as `figures/<name>.png` and linking it in `paper.md` via:

```
 ![This description will be the figure caption](path/to/image.png)
```


