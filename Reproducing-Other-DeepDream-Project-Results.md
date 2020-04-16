---

# TensorFlow 2.x DeepDream Tutorial

---

* Source: [TensorFlow 2.x DeepDream tutorial](https://www.tensorflow.org/tutorials/generative/deepdream)


First download the image used in the tutorial via `wget` (Linux) or [manually on Windows](https://www.tensorflow.org/tutorials/generative/deepdream_files/output_Y5BPgc8NNbG0_0.png):

```
wget https://www.tensorflow.org/tutorials/generative/deepdream_files/output_Y5BPgc8NNbG0_0.png
```

Download the Keras Inception V3 model using the `download_models.py` script or manually:

```
python models/download_models.py -models keras-inceptionv3
```

Now you can run neural-dream with:

```
python neural_dream.py -backend cudnn -dream_layers mixed4,mixed5 -content_image output_Y5BPgc8NNbG0_0.png
```

To use tiling:

```
python neural_dream.py -backend cudnn -dream_layers mixed4,mixed5 -content_image output_Y5BPgc8NNbG0_0.png -tile_size 256 -print_tile 1
```

The `-jitter` parameter controls random image shifts, and the `-disable_roll` flag will disable the random full image shifts used when tiling (only random shifts on tiles will be used if `-disable_roll` is enabled when tiling). 

---