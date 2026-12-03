# Sequence data for Son (2026), *Avulavirinae* in Korean wild birds

Every sequence used in the thesis, one CSV per serotype. The thesis prints only the size of
each analysis dataset (Appendix Table A3); these files are the sequence lists behind those
counts, and are what makes each dataset reproducible — which sequences were kept out of
those available on GenBank cannot be recovered from GenBank itself.

Genomes generated in this study, and genomes held in this laboratory that have no public
accession, are identified here by strain designation; their full metadata are in Appendix
Tables A1 and A2 of the thesis.

## Files

| File | Serotype | Sequences | Generated in this study |
|---|---|---|---|
| `APMV-1_classI.csv` | APMV-1 class I | 370 | 8 |
| `APMV-1_classII.csv` | APMV-1 class II | 1618 | 35 |
| `APMV-4.csv` | APMV-4 | 216 | 43 |
| `APMV-6.csv` | APMV-6 | 76 | 3 |
| `APMV-13.csv` | APMV-13 | 23 | 1 |
| `APMV-16.csv` | APMV-16 | 34 | 6 |

`bayes_factors.csv` holds every ordered region pair from the four discrete-trait runs
(74 rows). Appendix Table A4 of the thesis prints only the 17 that reached a Bayes factor
of 3. Columns: `dataset`, `from`, `to`, `posterior_probability`, `bayes_factor`,
`bf_is_lower_bound`, `transition_rate`, `support`. A Bayes factor flagged
`bf_is_lower_bound` was included in every sampled state, so its value is set by chain
length rather than by the data.

## Columns of the sequence files

| Column | Meaning |
|---|---|
| `accession` | GenBank accession, version suffix removed. Where no accession exists this is a strain designation and `this_study` is `yes`; full metadata for those are in Appendix Tables A1 and A2. |
| `this_study` | `yes` if the sequence was generated in this study. |
| `location` | Country, with the first-level administrative division where GenBank records one. `not recorded` where the submitter gave none. |
| `region` | Africa, Asia, Europe, North America, Oceania, South America, or `not recorded`. This is the raw continental assignment; the discrete-trait analyses used a regionalisation that splits East Asia out of Asia. |
| `collection_date` | As recorded in GenBank: a year, a year-month, or a full date. |
| `analyses` | Space-separated codes: `D` discrete trait analysis, `M` maximum-likelihood analysis of the fusion gene, `T` whole-genome time-scaled analysis, `S` selection analyses. |

Location, region and date are reported as deposited and have not been corrected, except
where a footnote in Appendix Table A2 says otherwise.

## Citing

> Son, Y. (2026). Sequence data for *Avulavirinae* in Korean wild birds [Data set]. GitHub. https://github.com/sonyongwoo/apmv-korea-wild-birds

These files accompany a master's thesis, Department of Veterinary Medicine, Konkuk
University. They are referenced from Appendix Tables A3 and A4 of that thesis.

## Provenance

Built by `18_appendix/doc/build_repo.js` from `appendix_data.json`, the same source as the
printed appendix, so the two cannot drift apart.
