# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-08

### Changed

- **BREAKING:** Path notation in the SAP S/4HANA Order Simulation data mappers updated from slash-separated to dot-separated format (e.g., `/lines/lineNumber` → `lines.lineNumber`).
- **BREAKING:** Plugin folder structure reorganized. SAP S/4HANA Order Simulation configuration files moved into `s4_order_simulation/` subfolders, and the paths in `plugin-manifest.yaml` were updated accordingly.
- **BREAKING:** The plugin now requires an additional destination named `s4-salesprice`, which points to the SAP S/4HANA Cloud Public Edition system.

### Added

- SAP S/4HANA Price Determination extension (`Determine Prices by External Provider`), which retrieves product prices with the Sales Price - Retrieve (Version 2) API. The SAP S/4HANA Order Simulation and SAP S/4HANA Price Determination extensions are now delivered together in this one plugin.

## [1.0.0] - 2026-08-03

### Added

- First stable public release.
