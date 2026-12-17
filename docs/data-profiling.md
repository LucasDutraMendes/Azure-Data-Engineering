# Dataset and initial profiling

Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The publisher describes approximately 100,000 orders placed between 2016 and 2018, including customer, product, payment, freight, order status and review information. Obtain the original files from the source and follow its usage terms; raw data is kept in Bronze storage rather than redistributed here.

## Profiling procedure

- Inspect data types, row counts and non-null counts.
- Review summary statistics, null counts, duplicates and a reproducible sample.
- Identify the grain of each source table and candidate primary and foreign keys.
- Keep identifier-like fields (including postal-code prefixes) as strings when leading zeros might be meaningful.
- Specify transformations and quality rules before implementing the Silver layer.

## Recorded observation

The customer table profiling recorded 99,441 rows. The postal-code prefix was initially inferred as an integer and reviewed as an identifier rather than a numerical measure. Initial data profiling and granularity review were completed during the lab; detailed per-table validation outputs will be added alongside reproducible scripts as the project progresses.

No validation result for an unexecuted pipeline is claimed.
