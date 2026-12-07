# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Calendar Versioning](https://calver.org/) (YY.MM.DD.MICRO).

## [Unreleased]

### Added

### Changed

### Fixed

### Deprecated

### Removed

### Security

## [26.12.07.0] - 2026-12-07
### Changed
- Updated Trivy scanner from v0.76.2 to v0.77.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0770-2026-12-01))

## [26.11.17.0] - 2026-11-17
### Changed
- Updated Trivy scanner from v0.76.1 to v0.76.2 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.76.2))

## [26.10.27.0] - 2026-10-27
### Changed
- Updated Trivy scanner from v0.76.0 to v0.76.1 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.76.1))

## [26.10.23.0] - 2026-10-23
### Changed
- Updated Trivy scanner from v0.75.0 to v0.76.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0760-2026-10-14))

## [26.10.12.0] - 2026-10-12
### Changed
- Updated Trivy scanner from v0.74.0 to v0.75.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0750-2026-10-01))

## [26.08.17.0] - 2026-08-17
### Changed
- Updated Trivy scanner from v0.73.0 to v0.74.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0740-2026-08-14))

## [26.08.12.0] - 2026-08-12
### Changed
- Updated Trivy scanner from v0.72.0 to v0.73.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0730-2026-08-03))

## [26.07.06.0] - 2026-07-06
### Changed
- Updated Trivy scanner from v0.71.2 to v0.72.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0720-2026-06-30))

## [26.06.27.0] - 2026-06-27
### Changed
- Updated Trivy scanner from v0.70.0 to v0.71.2

## [26.06.01.0] - 2026-06-01
### Changed
- Updated Trivy scanner from v0.69.3 to v0.70.0

## [26.03.04.0] - 2026-03-04
### Changed
- Updated Trivy scanner from v0.69.1 to v0.69.3 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.69.3))

## [26.02.06.0] - 2026-02-06
### Changed
- Updated Trivy scanner from v0.69.0 to v0.69.1 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.69.1))

## [26.02.03.1] - 2026-02-03
### Changed
- Increased default timeout to 15 mins

## [26.02.03.0] - 2026-02-03
### Changed
- Updated Trivy scanner from v0.68.2 to v0.69.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0690-2026-01-30))

## [26.01.12.0] - 2026-01-12
### Changed
- Updated Trivy scanner from v0.68.1 to v0.68.2 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.68.2))

## [25.12.09.0] - 2025-12-09
### Changed
- Updated Trivy scanner from v0.67.2 to v0.68.1 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.68.1))

## [25.10.13.0] - 2025-10-13
### Changed
- Updated Trivy scanner from v0.67.0 to v0.67.2 ([Release Notes](https://github.com/aquasecurity/trivy/releases/tag/v0.67.2))

## [25.10.10.1] - 2025-10-10
### Changed
- Updated Trivy scanner from v0.66.0 to v0.67.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0670-2025-09-30))

## [25.10.10.0] - 2025-10-10
### Changed
- trivy.default.yaml Fixes

## [25.09.17.0] - 2025-09-17
### Changed
- Updated Trivy scanner from v0.65.0 to v0.66.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0660-2025-09-02))
- Added a fault-tolerant cleanup workflow step: on a failed run the workflow will attempt to delete the update branch `update-trivy-<version>` locally and on the remote. If no such branch exists, the step exits without error.

## [25.08.19.0] - 2025-08-19
### Changed
- Version numbers in README and YAML-files are now updated in git as well as the release assets

## [25.08.15.0] - 2025-08-15
### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.17.0 to v1.18.0

## [25.08.15.0] - 2025-08-15
### Changed
- Documentation updates

## [25.08.14.0] - 2025-08-14
### Fixed
- There were some references to the old repository name still in the config files that cannot be reached anymore

## [25.08.13.0] - 2025-08-13
### Added
- In the before_script an update-checker for the template was added
  It will print a message when the currently used template is outdated and show where to find the latest version.

### Changed
- replace trivy.template.yaml with trivy.default.yaml and update related documentation
- Update URLs in templates to use a TRIVY_TEMPLATE_VERSION variable
- Updated Trivy GitLab CodeQuality plugin from v1.16.0 to v1.17.0

### Removed
* remove deprecated trivy.template.yaml file

## [25.08.12.0] - 2025-08-12
### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.15.0 to v1.16.0

## [25.08.06.2] - 2025-08-06

### Changed
- Table output can be configured now

## [25.08.06.1] - 2025-08-06

### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.13.0 to v1.15.0

## [25.08.06.0] - 2025-08-06

### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.2.0 to v1.13.0

## [25.08.05.1] - 2025-08-05

### Added
- New Workflows for updating trivy and the plugin to their latest versions

## [25.08.05.0] - 2025-08-05

### Added
- Trivy configuration merging: Automatic combination of template configuration with local `trivy.yaml`
- Version consistency: Release templates always reference the correct version of configuration files
- New configuration variables: `TRIVY_CONFIG_MERGE`, `TRIVY_TEMPLATE_CONFIG_URL`, `LOCAL_TRIVY_CONFIG`

### Changed
- All individual templates (`config-checks`, `license-checks`, `security-checks`) are now DEPRECATED
- Templates now show migration warnings when used
- GitHub Action now creates version-specific template files for releases

### Fixed
- Release templates now use correct URLs to their own version instead of `main` branch

### Deprecated
- `config-checks.template.yaml` - Use `trivy-scanning.template.yaml` with `PLUGIN_SEVERITY_MISCONFIG` instead
- `license-checks.template.yaml` - Use `trivy-scanning.template.yaml` with `PLUGIN_SEVERITY_LICENSE` instead  
- `security-checks.template.yaml` - Use `trivy-scanning.template.yaml` with `PLUGIN_SEVERITY_VULN` instead

## Usage

### Using New Features

```yaml
# Simple usage with automatic config merging
trivy-scan:
  extends: .trivy_scanning
  variables:
    IMAGE: "my-app:latest"
    DIRECTORY: "./"
    # Template automatically loads trivy.default.yaml and merges with local trivy.yaml
```

### Migration from Deprecated Templates

```yaml
# OLD (deprecated):
old-config-scan:
  extends: .config_scanning

# NEW (recommended):
new-config-scan:
  extends: .trivy_scanning
  variables:
    DIRECTORY: "./"
    PLUGIN_SEVERITY_MISCONFIG: "MEDIUM,HIGH,CRITICAL,UNKNOWN"
```

---

## How to Update the Changelog

1. **New features** → `Added` section
2. **Changes** → `Changed` section  
3. **Bug fixes** → `Fixed` section
4. **Deprecated features** → `Deprecated` section
5. **Removed features** → `Removed` section
6. **Security updates** → `Security` section

During a release, the `[Unreleased]` section is automatically renamed to the version number.
