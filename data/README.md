# Data sources and setup

Download the input data from the upstream providers and comply with their access, attribution and reuse terms. Original raw inputs are not redistributed with this repository. The local `.gitignore` protects downloaded files.

## BreastMNIST — MedMNIST v2

- Official source: [MedMNIST](https://medmnist.com/).
- Release: [MedMNIST v2 Zenodo record 6496656](https://doi.org/10.5281/zenodo.6496656).
- Download: [breastmnist.npz](https://zenodo.org/records/6496656/files/breastmnist.npz?download=1).
- Expected file: `data/breastmnist.npz` with official train/val/test image and label arrays.
- MD5: `750601b1f35ba3300ea97c75c52ff8f6` (matches the submitted file and official record).

The original partitions and class labels are maintained. Do not re-split the benchmark or include raw images in tracked files.

## Original input fingerprints (SHA-256)

| File | SHA-256 |
|---|---|
| `breastmnist.npz` | `3a22d2a4625e7dd8903f0f59030e81a3d0c222bece2e5e10927456cb50efdec1` |

These hashes were computed from the original submitted files. Download links were located from the original provider records; files were not re-downloaded during this packaging pass.
