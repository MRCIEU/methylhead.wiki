# Panel & Phenotype File Format

### `panel.csv`

| chr  | start     | end       | source | details   |
|------|-----------|-----------|--------|-----------|
| chr1 | 17338766  | 17338766  | age    | cg20822990 |

### `phenotype.csv`

* **Sample IDs** must match FASTQ filenames.  
* Columns: `Sample`, `variable1`, `variable2`, …  
* **No missing values** for model covariates (recommended).

### `models.csv`

* Column names must match phenotype variables.  
* Make sure `n_samples ≥ n_params + 1` (see EWAS notes).

For full examples, see the [README](../blob/main/readme.md).
