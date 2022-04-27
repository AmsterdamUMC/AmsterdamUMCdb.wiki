# AmsterdamUMCdb Changelog

All notable changes to the AmsterdamUMCdb project will be documented in this file.

## [1.0] - 2019-11-19

First publicly released version of AmsterdamUMCdb.

## [1.0.1] - 2020-01-19

### Security

- Reduces re-identification risk for additional adversary attacks by outlier suppression based on presumed background
  knowledge.

### Fixed/Changed

- `admissions`: Uses the more common 'height' for tallness (human height or stature) instead of 'length' in the
  admissions table (columns: `heightgroup`, `heightsource`).

## [1.0.2] - 2020-02-29

### Security

- Reduces re-identification risk by removing additional quasi-identifiers.

### Fixed/Changed

- `admissions`: Fixes incorrect labeling of ICU (`IC`) patients as MCU (`MC`) patient in the `location` column of
  the `admissions` table.
- `numericitems`: Fixes an error in temperature values due to a conversion error from degrees Fahrenheit to Celsius.
