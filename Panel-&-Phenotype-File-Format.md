# Panel & Phenotype File Format

## panel.csv

| source | details    | chr | start     | end       |
| ------ | ---------- | --- | --------- | --------- |
| age    | cg20822990 | 1   | 17338766  | 17338766  |

## phenotype.csv

- Sample IDs must match FASTQ filenames.
- Columns: Sample, variable1, variable2, ...
- No missing values for model covariates (recommended).

## models.csv

- Variables must match phenotype columns.
- n_samples >= (n_params + 1) (see EWAS notes).

Detailed examples are in [README](../blob/main/readme.md).
