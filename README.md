# Minimizers

A collection of the best minimizer orders we have found so far (over binary and DNA alphabets).

## Table of Contents

- [Introduction](#introduction)
- [Sources](#sources)
- [Repository Layout](#repository-layout)
- [Metrics](#metrics)
- [`best-orders.csv`](#best-orderscsv)
- [`individual-orders`](#individual-orders)
  - [`ranks`](#ranks)
  - [`visual`](#visual)
- [Contact](#contact)

## Introduction

This repository archives minimizer **orders** (rankings of k-mers) that achieve strong performance under specific metrics. Each order is stored in a machine-readable summary table and as standalone text files for easy inspection.

Orders are grouped by the metric they optimize, then by alphabet (`binary` or `DNA`).

## Sources

Most orders were generated with:

- **[GreedyMini](https://github.com/OrensteinLab/GreedyMini)** — [*GreedyMini: Generating low-density DNA minimizers*](https://academic.oup.com/bioinformatics/article/41/Supplement_1/i275/8199415)
- **[OptMini](https://github.com/OrensteinLab/OptMini)** — [*Generating minimum-density minimizers*](https://www.biorxiv.org/content/10.64898/2026.01.25.701585v1)

## Repository Layout

```
{metric}/
  {alphabet}/   # binary/ or dna/
    best-orders.csv
    individual-orders/
      ranks/
      visual/
```

Example:

```
lowest-density/
  binary/
    best-orders.csv
    individual-orders/
      ranks/
      visual/
  dna/
    best-orders.csv
    individual-orders/
      ranks/
      visual/
```

## Metrics

Each top-level subfolder stores minimizers that optimize a specific metric:

| Metric | Description |
|--------|-------------|
| [`lowest-density`](lowest-density/) | Minimizer orders with low/est density over the listed `(k, w)` ranges |

## `best-orders.csv`

Each `{metric}/{alphabet}/best-orders.csv` file is the main index of all orders for that metric and alphabet.

| Column | Description |
|--------|-------------|
| `k` | k-mer length |
| `w` | Window label. Either an exact window size (e.g. `5`), a closed range (e.g. `13-26`), or an open range (e.g. `8+`) indicating the values of `w` for which the order is the best that we found / optimal |
| `order` | k-mers in rank order (best / lowest rank first), as a list of strings (`'0'`/`'1'` for binary, `'A'`/`'C'`/`'G'`/`'T'` for DNA) |
| `ranks` | Full rank array (see [ranks format](#ranks) below) |
| `UHS size` | The size of the universal hitting set compatible with the minimizer order. |

### Alphabets and Representations

- **Binary (`binary`, $\Sigma = 2$):**
  - Alphabet: `{'0', '1'}`.
  - Rank array length is $2^k$. Entry `ranks[i]` is the rank of the k-mer whose 0-based binary index is $i$ (leftmost bit = first position). Unranked k-mers are assigned sentinel $2^k$ (e.g. $16$ for $k=4$, $128$ for $k=7$).
  - `order`: list of binary strings (e.g. `['0101', '0001', ...]`).
- **DNA (`dna`, $\Sigma = 4$):**
  - Alphabet: `{'A', 'C', 'G', 'T'}`, mapped from base-4 digits via $0 \to \text{A}, 1 \to \text{C}, 2 \to \text{G}, 3 \to \text{T}$.
  - Rank array length is $4^k$. Entry `ranks[i]` is the rank of the k-mer whose 0-based 4-ary index is $i = \sum_{j=0}^{k-1} d_j \cdot 4^{k-1-j}$ (leftmost nucleotide = first position). Unranked k-mers are assigned sentinel $4^k$ (e.g. $64$ for $k=3$, $256$ for $k=4$, $1024$ for $k=5$, $4096$ for $k=6$, $16384$ for $k=7$).
  - `order`: list of DNA strings (e.g. `['CGC', 'CAC', ...]`).

### Density and Density Factor

For alphabet size $\Sigma$ (where $\Sigma = 2$ for binary and $\Sigma = 4$ for DNA), window size $w$, k-mer size $k$, and number of charged windows $C$:

$$\text{Density} = \frac{C}{\Sigma^{w+k}}$$

$$\text{Density Factor} = (w + 1) \cdot \text{Density} = \frac{(w + 1) \cdot C}{\Sigma^{w+k}}$$

When several rows share the same `(k, w)` but differ in their order, they are distinguished in `individual-orders/` by filename suffixes (`-1st`, `-2nd`, `-3rd`, …) and are sorted by `UHS size` ascending within each `(k, w)` group in the CSV.

## `individual-orders`

The same orders from `best-orders.csv`, exported one file per row.

### `ranks`

One file per order containing the rank array on a single line, in the same format as the `ranks` column.

Example binary (`k4-w5-1st.txt`):

```
[3, 16, 0, 16, 16, 16, 1, 2, 16, 16, 4, 16, 16, 16, 5, 6]
```

Example DNA (`k3-w2.txt`):

```
[36, 12, 64, 30, 64, 64, 64, 64, 34, 10, 35, 33, 64, 15, 64, 64, 64, 1, 64, 8, 64, 7, 64, 64, 64, 0, 64, 3, 64, 2, 64, 6, 64, 11, 64, 29, 64, 64, 64, 64, 64, 64, 64, 64, 64, 14, 64, 64, 64, 4, 64, 64, 64, 64, 64, 64, 64, 5, 64, 64, 64, 9, 64, 64]
```

### `visual`

One file per order with **one k-mer per line** (in binary or DNA), in rank order (best first). This matches the `order` column but is easier to read.

Example binary (`k4-w5-1st.txt`):

```
0010
0110
0111
0000
1010
1110
1111
```

Example DNA (`k3-w2.txt`):

```
CGC
CAC
CTC
CGT
TCA
...
```


## Contact

For questions about this repository, contact tziony.i@gmail.com or shur@datalab.cs.biu.ac.il.
