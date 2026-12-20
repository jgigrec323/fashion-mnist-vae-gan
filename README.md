# Fashion-MNIST: generation and ten-class classification

Individual project for *Special Topics in Artificial Intelligence* (Assoc. Prof. Dr. Seda Karateke).
Student: Jean Galant Yombouno (262168017).

Repository: https://github.com/jgigrec323/fashion-mnist-vae-gan (submitted version: release tag `v1.0`)

**Research question.** How do VAE and GAN outputs compare under a fixed data and training budget, and which
discriminative model better distinguishes the clothing categories?

## Results

| Generation (lower MMD² is better) | MMD² | Test reconstruction MSE |
|---|---|---|
| VAE | 0.0553 | 0.0255 |
| GAN | 0.0719 | not applicable |

| Classification (2,000 test images) | Accuracy | Macro-F1 |
|---|---|---|
| Majority reference | 0.1000 | 0.0182 |
| Logistic regression | 0.8280 | 0.8283 |
| MLP | 0.8685 | 0.8691 |

Full tables, curves, image grids, error analysis and limitations are in the notebook.

## Files

| File | Content |
|---|---|
| `fashion_mnist_project.ipynb` | the whole project, with outputs |
| `requirements.txt` | exact package versions used |
| `splits/fit_indices.csv`, `val_indices.csv`, `test_indices.csv` | the selected images, as positions in the official train or test set |
| `splits/mmd_sigma_fit_indices.csv`, `mmd_test_indices.csv`, `mmd_sigma.txt` | the images and the σ used for MMD² |

## How to reproduce

Requires Python 3.12.

```bash
python3.12 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab fashion_mnist_project.ipynb
```

Then choose **Run > Restart Kernel and Run All Cells**. It takes under a minute on a laptop CPU and
recreates every table and figure, including the two result tables in Part 8.

- **Data access.** The notebook downloads Fashion-MNIST itself with
  `torchvision.datasets.FashionMNIST(root="data", download=True)`. The `data/` folder is not in this
  repository.
- **Cleaning.** None is needed. Pixels are divided by 255 to lie in [0, 1]; the GAN rescales them to [−1, 1].
  No image is excluded.
- **Partitions.** With seed 42, 1,000 fitting and 200 validation images per class are drawn without overlap
  from the official training set, and 200 test images per class from the official test set (10,000 / 2,000 /
  2,000). The notebook recreates the same selection and rewrites the files in `splits/`.
- **Seeds.** 42 everywhere: partitions, σ subset, MMD test subset, model initialisation, batch order, GAN
  noise and generated samples.
- **Hardware used.** Apple M2 laptop, 8 GB memory, CPU only. Training times vary slightly between runs; all
  other numbers are identical.

## Use of AI

Anthropic **Claude Code** with the model **Claude Fable 5.2** (`claude-fable-5-2`) was used on 20 and 21
December 2026 to explain the concepts, write the notebook code and text, and prepare this repository. No other
AI tool was used. All reported numbers are measured results from running the notebook. The full declaration,
with scope and verification, is in the notebook section "Use of AI declaration".

## References

The full list, with where each source is used, is in the notebook section "References". Main sources:

- Xiao, H., Rasul, K., & Vollgraf, R. (2017). *Fashion-MNIST: a novel image dataset for benchmarking machine
  learning algorithms.* arXiv:1708.07747. https://arxiv.org/abs/1708.07747
- Kingma, D. P., & Welling, M. (2014). *Auto-encoding variational Bayes.* ICLR. https://arxiv.org/abs/1312.6114
- Goodfellow, I., et al. (2014). *Generative adversarial nets.* NeurIPS 27. https://arxiv.org/abs/1406.2661
- Gretton, A., et al. (2012). *A kernel two-sample test.* JMLR, 13, 723–773.
  https://jmlr.org/papers/v13/gretton12a.html
- Karateke, S. (2026). *Generative vs Discriminative Models* [lecture slides, 8–15 December 2026].

Fashion-MNIST is distributed by Zalando Research under the MIT licence
(https://github.com/zalandoresearch/fashion-mnist). This repository does not redistribute the images.
