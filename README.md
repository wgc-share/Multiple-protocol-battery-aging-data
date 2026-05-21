# Public Preview of Battery Parquet Data

This folder contains a preview subset of the battery cycling data for public release.

## Contents

- `CC_*.parquet`: preview files converted from the original `CCCV_*.parquet` files.
- `DST_*.parquet`: preview files from the original DST files.
- `INS_*.parquet`: preview files converted from the original `Ins_*.parquet` files.
- `Random_*.parquet`: preview files from the original Random files.

## Preview rule

Each parquet file keeps only the first 10 cycles of the corresponding original battery file.
The original `Cycle_ID` values are preserved inside each file.

## Columns

Each parquet file contains the following columns:

- `WorkCondition`
- `Battery_ID`
- `Cycle_ID`
- `Step_ID`
- `Description`
- `Cycle_Capacity`
- `Voltage`
- `Current`
- `Temp`
- `Capacity_Series`

## Notes

- The preview subset is intended for paper release before the full dataset is published.
- The files are organized by operating condition and battery index.
- `CCCV` has been renamed to `CC` for the public-facing file names.
- `Ins` has been renamed to `INS` for consistency.

## File generation summary

| Public file | Kept cycles | Kept rows | Cycle range |
|---|---:|---:|---:|
| CC_1.parquet | 10 | 90125 | 1-10 |
| CC_2.parquet | 10 | 90758 | 1-10 |
| CC_3.parquet | 10 | 89310 | 1-10 |
| CC_4.parquet | 10 | 90279 | 1-10 |
| CC_5.parquet | 10 | 89619 | 1-10 |
| CC_6.parquet | 10 | 91093 | 1-10 |
| CC_7.parquet | 10 | 90664 | 1-10 |
| CC_8.parquet | 10 | 89836 | 1-10 |
| DST_1.parquet | 10 | 172779 | 1-10 |
| DST_2.parquet | 10 | 172501 | 1-10 |
| DST_3.parquet | 10 | 172316 | 1-10 |
| DST_4.parquet | 10 | 172555 | 1-10 |
| DST_5.parquet | 10 | 172696 | 1-10 |
| DST_6.parquet | 10 | 172681 | 1-10 |
| DST_7.parquet | 10 | 171946 | 1-10 |
| DST_8.parquet | 10 | 172567 | 1-10 |
| INS_1.parquet | 10 | 64401 | 1-10 |
| INS_2.parquet | 10 | 64213 | 1-10 |
| INS_3.parquet | 10 | 64152 | 1-10 |
| INS_4.parquet | 10 | 64428 | 1-10 |
| INS_5.parquet | 10 | 69048 | 1-10 |
| INS_6.parquet | 10 | 68660 | 1-10 |
| INS_7.parquet | 10 | 69018 | 1-10 |
| INS_8.parquet | 10 | 65233 | 1-10 |
| Random_1.parquet | 10 | 89099 | 1-10 |
| Random_2.parquet | 10 | 90373 | 1-10 |
| Random_3.parquet | 10 | 90150 | 1-10 |
| Random_4.parquet | 10 | 89584 | 1-10 |
| Random_5.parquet | 10 | 89786 | 1-10 |
| Random_6.parquet | 10 | 89848 | 1-10 |
| Random_7.parquet | 10 | 89192 | 1-10 |
| Random_8.parquet | 10 | 89713 | 1-10 |
