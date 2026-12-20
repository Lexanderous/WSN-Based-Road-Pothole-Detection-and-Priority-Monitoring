# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-20

### Added
- Contiki 3.0 firmware for sink, roadside gateways and vehicles (Tmote Sky).
- Cooja demo scenarios, scenario generator and 40-run headless experiment.
- Analysis pipeline for PDR, delay, hops, throughput, recovery time and power.
- YOLOv8s pothole detector and repair priority ranking.
- Project report and presentation.
- Continuous integration: Python lint, reproduction of the results tables from the raw logs,
  and a firmware build with the msp430 toolchain.
- Citation metadata, license, contribution guide and issue templates.

### Changed
- Machine-learning and deck scripts no longer depend on paths from the original laptop:
  working folder, GPU device and deck location are configurable through
  `WSN_ML_WORK`, `WSN_ML_DEVICE` and `WSN_DECK_DIR`.
- Dependencies are listed in `requirements.txt` and `requirements-ml.txt`.
