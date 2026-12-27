# Deep learning notebooks and data

My early TensorFlow experiments start with handwritten digits. The two vision notebooks use the same training and validation files, so you can follow what changes when batch normalization enters the network.

## Notebook guide

| Notebook | What to look for |
| --- | --- |
| [Multilayer perceptron](vision_apps/MLP.ipynb) | Follow a batch from CSV input through the hidden layers to the output logits and saved checkpoint. |
| [Batch normalization](vision_apps/Batch%20Normalization.ipynb) | Compare the two ways of defining the network. Choose one per session to avoid reusing variable names. |
| [FrozenLake](re_inforce/Value%2CPolicy%20Iteration%20.ipynb) | The loop samples random actions for 100 episodes. Value and policy iteration are still open exercises. |

## Revisit the experiments

Open each notebook in Jupyter with its own folder as the working directory. Both vision notebooks read the [digit CSVs](vision_apps/data/mnist_example/) and write to [trained_models](vision_apps/trained_models/). Use a copy if you want to preserve the saved checkpoints.

The vision examples use TensorFlow 1.x graph APIs such as `tf.placeholder` and `tf.Session`, plus NumPy, pandas and tqdm. The reinforcement learning notebook uses NumPy, Matplotlib and the older Gym `FrozenLake-v0` environment with a four-value `step` result. Port these calls before using a modern environment.

The [text samples](text_apps/data/embed_data/) include training and validation splits. The [original word2vec archive](https://code.google.com/archive/p/word2vec/) is a separate resource for pretrained Google News vectors.

## Why all the interest in deep learning?

![Frequency of the word “deep” in NIPS papers from 1987 to 2015](nips.png)
