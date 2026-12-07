# Changelog

Alle wichtigen Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.0.0/),
und dieses Projekt folgt [Calendar Versioning](https://calver.org/) (YY.MM.DD.MICRO).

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
- Standard Timeout auf 15 Min erhöht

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
- trivy.default.yaml Korrekturen

## [25.09.17.0] - 2025-09-17
### Changed
- Updated Trivy scanner from v0.65.0 to v0.66.0 ([Changelog](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0660-2025-09-02))
- Neuer Workflow-Schritt zur Bereinigung: Bei einem fehlgeschlagenen Lauf versucht der Workflow, den Update-Branch `update-trivy-<version>` lokal und remote zu löschen, falls vorhanden. Der Schritt ist fehlertolerant und macht nichts, wenn kein Branch existiert.

## [25.08.19.0] - 2025-08-19
### Changed
- Versionsnummern in README und YAML-Dateien werden jetzt zusätzlich zu den Release-assets auch in git geupdated

## [25.08.15.0] - 2025-08-15
### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.17.0 to v1.18.0

## [25.08.15.0] - 2025-08-15
### Changed
- Dokumentations-Anpassungen

## [25.08.14.0] - 2025-08-14
### Fixed
- Passt die Repository-URL an einigen Stellen an die noch auf den alten Namen verweisen und nicht mehr erreicht werden konnten.

## [25.08.13.0] - 2025-08-13
### Added
- Im before_script wurde ein update-check für das template hinzugefügt
  Der gibt eine Nachricht aus wenn das aktuell genutzte Template veraltet ist und zeigt an wo die neueste Verison zu finden ist.

### Changed
- trivy.template.yaml durch trivy.default.yaml ersetzen und Dokumentation anpassen
- URLs in den Templates wurden angepasst um eine TRIVY_TEMPLATE_VERSION Variable statt einer fixen Versionsnummer zu benutzen
- Updated Trivy GitLab CodeQuality plugin from v1.16.0 to v1.17.0

### Removed
- veraltete trivy.template.yaml Datei wurde entfernt

## [25.08.12.0] - 2025-08-12
### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.15.0 to v1.16.0

## [25.08.06.3] - 2025-08-06
## [25.08.06.2] - 2025-08-06

### Changed
- Tabellen-Ausgabe ist jetzt konfigurierbar

## [25.08.06.1] - 2025-08-06

### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.13.0 to v1.15.0

## [25.08.06.0] - 2025-08-06

### Changed
- Updated Trivy GitLab CodeQuality plugin from v1.2.0 to v1.13.0

## [25.08.05.1] - 2025-08-05

### Added
- Neue Workflows um trivy und das Plugin auf die jeweils neueste Version zu updaten

## [25.08.05.0] - 2025-08-05

### Added
- Trivy-Konfiguration Merging: Automatische Kombination von Template-Konfiguration mit lokaler `trivy.yaml`
- Versionskonsistenz: Release-Templates referenzieren immer die korrekte Version der Konfigurationsdateien
- Neue Konfigurationsvariablen: `TRIVY_CONFIG_MERGE`, `TRIVY_TEMPLATE_CONFIG_URL`, `LOCAL_TRIVY_CONFIG`

### Changed
- Alle individuellen Templates (`config-checks`, `license-checks`, `security-checks`) sind jetzt DEPRECATED
- Templates zeigen jetzt Migrations-Warnungen bei der Verwendung
- GitHub Action erstellt jetzt versionsspezifische Template-Dateien für Releases

### Fixed
- Release-Templates verwenden jetzt korrekte URLs zu ihrer eigenen Version statt `main` Branch

### Deprecated
- `config-checks.template.yaml` - Nutze stattdessen `trivy-scanning.template.yaml` mit `PLUGIN_SEVERITY_MISCONFIG`
- `license-checks.template.yaml` - Nutze stattdessen `trivy-scanning.template.yaml` mit `PLUGIN_SEVERITY_LICENSE`  
- `security-checks.template.yaml` - Nutze stattdessen `trivy-scanning.template.yaml` mit `PLUGIN_SEVERITY_VULN`

### Removed

### Security

## Verwendung

### Neue Funktionen nutzen

```yaml
# Einfache Verwendung mit automatischem Config-Merging
trivy-scan:
  extends: .trivy_scanning
  variables:
    IMAGE: "my-app:latest"
    DIRECTORY: "./"
    # Template lädt automatisch trivy.default.yaml und merged mit lokaler trivy.yaml
```

### Migration von deprecated Templates

```yaml
# ALT (deprecated):
old-config-scan:
  extends: .config_scanning

# NEU (empfohlen):
new-config-scan:
  extends: .trivy_scanning
  variables:
    DIRECTORY: "./"
    PLUGIN_SEVERITY_MISCONFIG: "MEDIUM,HIGH,CRITICAL,UNKNOWN"
```

---

## Wie man das Changelog aktualisiert

1. **Neue Funktionen** → `Added` Sektion
2. **Änderungen** → `Changed` Sektion  
3. **Bugfixes** → `Fixed` Sektion
4. **Veraltete Features** → `Deprecated` Sektion
5. **Entfernte Features** → `Removed` Sektion
6. **Sicherheitsupdates** → `Security` Sektion

Bei einem Release wird der `[Unreleased]` Abschnitt automatisch in die Versionsnummer umbenannt.
