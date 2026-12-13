# inksynth

This project is implementation of model that can generate handwritten text
based on example of handwriting and the text to generate.

## Example

**Reference style image**:

<img width="384" height="64" alt="czechoslovak" src="https://github.com/user-attachments/assets/b2eb0746-669b-4dbd-9a7e-13c0bdd4b5d7" />

**Output image** for text `"hello"`:

<img width="161" height="64" alt="final" src="https://github.com/user-attachments/assets/1bce8994-09ed-4033-a153-2f4fb6a2b00f" />

## Architecture

<img width="1704" height="696" alt="model" src="https://github.com/user-attachments/assets/49ea9345-360e-4b49-a7d9-c9cfd1b01241" />

- **Input**: Reference style image and text to generate.
- **Style Encoder**: Convolutional network creating style embeddings.
- **Content Encoder**: Embeddings table of individual characters.
- **Diffusion Model**: Modified [DiT](https://github.com/facebookresearch/DiT)
  - Content supplied to Diffusion Model using Cross Attention.

## Dataset

For training we used dataset from the [One-DM project](https://github.com/dailenson/One-DM).
The dataset is available [here](
    https://drive.google.com/drive/folders/108TB-z2ytAZSIEzND94dyufybjpqVyn6
).

## Usage

Show help:
```sh
./main.py --help
```

Pretrain style model:
```sh
./main.py train-style [-d <path-to-dataset>] [-e <epoch-cnt>] \
    [-b <batch-size>] [-o <output-dir>]
```

Train the model:
```sh
./main.py train [-d <path-to-dataset>] [-e <epoch-cnt>] [-b <batch-size>] \
    [-m <model-to-continue-training>] [-o <output-dir>] \
    [--style-model <pretrained-style-model>]
```

Run the model on style image and text:
```sh
./main.py run -m <path-to-model> -t <text> -s <style-image> [-o <output-img>]
```

# Links

- [DiT](https://github.com/facebookresearch/DiT)

Inspiration:
- [One-DM](https://arxiv.org/pdf/2409.04004)
- [DiffusionPen](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/11492.pdf)
