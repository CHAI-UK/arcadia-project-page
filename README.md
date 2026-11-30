# arcadia-project-page
Project page for paper "Large Language Models Extend Known Research But Do Not Create New Research Directions"

- Page: https://chai-uk.github.io/arcadia-project-page/
- Paper: https://arxiv.org/abs/2610.17439

The page is a single static `index.html`. It loads its data from `data/`:

- `topics.json`: the six showcase topics, the largest topic in each field.
- `topic_<id>.json`: for each topic, one shared t-SNE map of 3,220 human papers and the 50 hypotheses from each of the eight models, with the DTC, DNS and ONS scores.
- `findings.json`: the estimates behind Figures 2–6.

To preview it locally, serve the folder rather than opening the file directly, because the page fetches `data/`:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
