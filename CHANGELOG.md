# Changelog

All notable changes to the StableLift pipeline.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.1.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [3.1.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [3.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [2.3.2] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [2.3.1] - 2026-10-06

### Changed

- Update module submodule with CRAM validation handling

## [2.3.0] - 2026-08-28

### Changed

- Tar process logs on success

## [2.2.0] - 2026-08-27

### Changed

- Save input VCF with annotations as a final output

## [2.1.0] - 2026-07-08

### Added

- Add Singularity containerization profile

## [2.0.0] - 2026-05-29

### Added

- Add containerization profiles
- Option for expanding exit codes on a process level to trigger retry

### Changed

- Use `TheBoutrosLab` submodules
- BCFtools-score `v1.22_score-1.22-20250819`
- BEDtools `v2.31.1`
- GATK `v4.6.2.0`
- PipeVal `v5.2.0`
- SAMtools `v1.23`

### Removed

- Usage of `addParams`

## [1.1.0] - 2024-10-17

### Added

- Add Delly2-sSV support
- Add preprocessing script for Strelka2 VCFs to add GT field for Funcotator
- Add process to split large VCFs to parse in chunks

### Changed

- Standardize annotation workflow to always annotate variants after LiftOver
- Rename Delly2 to Delly2-gSV
- Upgrade to score version 1.20

## [1.0.0] - 2024-09-10

### Added

- Add workflow for SNV callers (Mutect2, HaplotypeCaller, Strelka2, Muse2, SomaticSniper)
- Add workflow for SV caller (Delly2)
- Add pipeline diagram
- Add reverse liftover (GRCh38 -> GRCh37) for SNV branch
- Add reverse liftover (GRCh38 -> GRCh37) for SV branch
- Add optional `target_threshold` and `target_specificity` parameters
- Add NFTest cases for all variant callers and directions

### Changed

- Sort VCF after liftover in SV branch
- Hide parametric complexity behind simpler user inputs
- Downgrade to score version 1.16

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/releases/tag/v1.0.0
[1.1.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v1.0.0...v1.1.0
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v1.1.0...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.0.0...v2.1.0
[2.2.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.1.0...v2.2.0
[2.3.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.2.0...v2.3.0
[2.3.1]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.3.0...v2.3.1
[2.3.2]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.3.1...v2.3.2
[3.0.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v2.3.2...v3.0.0
[3.1.0]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v3.0.0...v3.1.0
[3.1.1]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v3.1.0...v3.1.1
[unreleased]: https://github.com/TheBoutrosLab/pipeline-StableLift/compare/v3.1.1...HEAD
