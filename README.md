# Minimizers

A collection of the best minimizer orders we have found so far (currently over binary alphabets only).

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
  binary/   (or DNA/)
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
| `w` | Window label. Either an exact window size (e.g. `5`), a closed range (e.g. `13-26`), or an open range (e.g. `8+`) indicating the values of `w` for which the order is the best that we found /optimal |
| `order` | k-mers in rank order (best / lowest rank first), as a list of **binary** strings |
| `ranks` | Full rank array (see [ranks format](#ranks) below) |
| `UHS size` | The size of the universal hitting set compatible with the minimizer order. |

**Rank array (`ranks` column).** Length `2^k`. Entry `ranks[i]` is the rank of the k-mer whose **0-based binary index** is `i` (leftmost bit = first position). K-mers that are not ranked are assigned the value `2^k` (e.g. `128` for `k = 7`).

**Order (`order` column).** The same minimizer written as the sequence of binary k-mers from rank `0` (best) onward. Only ranked k-mers appear; length equals `UHS size`.

When several rows share the same `(k, w)` but differ in their order, they are distinguished in `individual-orders/` by filename suffixes (`-1st`, `-2nd`, `-3rd`, …) and are sorted by `UHS size` ascending within each `(k, w)` group in the CSV.

## `individual-orders`

The same orders from `best-orders.csv`, exported one file per row.

### `ranks`

One file per order containing the rank array on a single line, in the same format as the `ranks` column.

Example (`k4-w5-1st.txt`):

```
[3, 16, 0, 16, 16, 16, 1, 2, 16, 16, 4, 16, 16, 16, 5, 6]
```

### `visual`

One file per order with **one binary k-mer per line**, in rank order (best first). This matches the `order` column but is easier to read.

Example (`k4-w5-1st.txt`):

```
0010
0110
0111
0000
1010
1110
1111
```


## Contact

For questions about this repository, contact tziony.i@gmail.com or shur@datalab.cs.biu.ac.il.
