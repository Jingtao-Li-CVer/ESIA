# ESIA
Official implementation for ESIA method

## Data

ESIA is evaluated on the GSA benchmark. GSA covers 55 sudden events in six categories: dam breaks, fires, fire points, marine debris, oil leaks and water blooms. Each event is a Sentinel-2 time series (10 bands, 10 m) that ends in a labelled post-event scene.

GSA is hosted in the `GSA/` folder of the Hugging Face dataset [JingtaoLi/E2Forecast-data](https://huggingface.co/datasets/JingtaoLi/E2Forecast-data/tree/main/GSA):

```bash
pip install -U huggingface_hub
hf download JingtaoLi/E2Forecast-data --repo-type dataset --include "GSA/raw/*" --local-dir data   # 29 GB
```

`GSA/raw/<category>/<event>/<YYYY-MM-DD-hh-mm-ss>.tif` are float32 reflectance images in [0, 1], with bands B02 B03 B04 B05 B06 B07 B08 B8A B11 B12. `<timestamp>_label.tif` is the uint8 label of the post-event scene.
