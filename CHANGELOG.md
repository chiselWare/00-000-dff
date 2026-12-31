# CHANGELOG.md
## [0.11.1] - 2026-12-31
### Added
- User Guide title page shows an optional organizational logo. Replace the
  placeholder `images/org_logo.png`, or delete it if you have no organization
- User Guide title page is marked "Under Development" until the core is certified
### Removed
- chiselWare logo from the core repository

## [0.11.0] - 2026-12-12
### Changed
- Update to chiselWare 0.11.0

## [0.10.3] - 2026-11-29
### Added
- 
### Fixed
- Devcontainer should point to 0.10.1 image
### Changed
- 

## [0.10.2] - 2026-11-23
### Added
- Add release into the ci-promotion workflow
### Fixed
- 
### Changed
- Stop tracking generated PDFs and version.tex so that `make all` doesn't dirty an unmodified repo

## [0.10.1] - 2026-11-22
### Added
- 
### Fixed
- 
### Changed
- release-docs.yaml updated to use SSE container 0.10.1

## [0.10.0] - 2026-11-21
### Added
- 
### Fixed
- 
### Changed
- Aligned with chiselWare 0.10.0

## [0.9.5] - 2026-11-19
### Added
- New `promote-ci` and `release-docs` workflow for promotion to main and User Guide tied to release tag
- Automatically add version to user guide title page derived from the GitHub release tag
- Introduce `CODEOWNERS` file that requires chiselWare admin review before certification is final
### Fixed
- Several errors in `.gitignore`
### Changed
- `Makefile` no longer requires customization, everything derived from `build.sbt`
- Derive `coreVersion` from GitHub tag vs a customization of `build.sbt`

## [0.9.4] - 2026-11-07
### Added
-  
### Fixed
- 
### Changed
- Align to multiple changes in chiselWare 0.9.4 infrastructure 

## [0.9.3] - 2026-11-07
### Added
-  
### Fixed
- Corrected issue with dirty commit message in Verilog headers
### Changed
- 

## [0.9.2] - 2026-11-06
### Added
-  
### Fixed
- Corrected build.sbt to point at correct verilogHeaders package in Maven
### Changed
- 

## [0.9.1] - 2026-11-06
### Added
-  Add 'conformance' target to Makefile
### Fixed
- scalafix.conf, scalafix-test.conf, scalafmt.conf updates to support CWS rules
### Changed
- Tweak to build.sbt and Makefile to support new 'conformance' make target

## [0.8.5] - 2026-10-07
### Added
- build.sbt to allow images in Scaladoc pages
### Fixed
- Use variables for params in cov and ipf targets in Makefile
- Update UG to use factory method as required
- Fixed formatting on LICENSE.MD
### Changed
- Simplified fromMap code to remove trap for bad values; checking should be pushed to IPF code
- Changed license header to use SPDX identifier

## [0.8.4] - 2026-09-26
### Changed
- Changed self-hosted runner to GitHub-hosted runner with container

## [0.8.3] - 2026-07-26
### Added
- Dev Container
### Fixed
- Typo is GitHub URL in User Guid<!--  -->e
### Changed
- Improvements to build.sbt to reduce customizations
- Improvements to Makefile reduce customizations
- Removed DEVELOPERS.md consolidate developer instructions in CWDG

## [0.8.0] - 2025-06-05
### Added
- Add support for formal verification
- Add helper object to support factory method instantiation
### Fixed
- 
### Changed
- 
