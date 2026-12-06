# Ebenhoeh80/.github

[![Sponsor auf GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20auf%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Über PayPal spenden](https://img.shields.io/badge/%E2%9D%A4%20%C3%9Cber%20PayPal%20spenden-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

[English](README.md) · Deutsch · [Français](README.fr.md) · [Español](README.es.md)


Gemeinsame Community-Health-Dateien und wiederverwendbare Workflows für meine Home-Assistant-Integrationen
([welock-bluetooth](https://github.com/Ebenhoeh80/welock-bluetooth),
[zte-h186](https://github.com/Ebenhoeh80/zte-h186),
[ha-maxcube](https://github.com/Ebenhoeh80/ha-maxcube), …).

GitHub verwendet diese Dateien als **Standardwerte** für jedes Repository dieses Kontos, das keine eigene Kopie hat: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `FUNDING.yml` und die Issue-Vorlagen in `ISSUE_TEMPLATE/`. Ein Repository kann jede dieser Dateien weiterhin überschreiben.

## Wiederverwendbarer Workflow: Release-ZIP

`.github/workflows/release-zip.yml` baut das HACS-Release-ZIP, prüft, ob der Tag zur Version in `manifest.json` passt, und legt das GitHub-Release an oder aktualisiert es mit dem passenden Abschnitt aus `CHANGELOG.md` und dem angehängten ZIP.

Verwendung in einem Repository (`.github/workflows/release-zip.yml`):

```yaml
name: Release zip
on:
  push:
    tags: ["v*"]
permissions:
  contents: write
jobs:
  release:
    uses: Ebenhoeh80/.github/.github/workflows/release-zip.yml@v1
    with:
      domain: welock   # folder under custom_components/
```

Das ZIP enthält die Integrationsdateien im Wurzelverzeichnis (wie HACS es mit `zip_release` erwartet); `hacs.json` benötigt `"zip_release": true` und `"filename": "<domain>.zip"`.

Versionen dieses Workflows sind getaggt (`v1`, …); Aufrufer fixieren einen Major-Tag.

## GitHub Sponsors (vorbereitet, nicht aktiv)

[GITHUB-SPONSORS.md](GITHUB-SPONSORS.md) (Englisch und Deutsch) enthält die Profiltexte, die vorgeschlagenen Stufen und die Schritte für die einmalige Einrichtung. `tools/activate_sponsors.py` fügt den Sponsor-Button in die Funding-Datei und die READMEs der Repositories ein, sobald GitHub das Profil freigegeben hat.

## Unterstützung

Wenn dieses Projekt dir Zeit spart oder dir hilft, kannst du die weitere Entwicklung unterstützen:

- [Sponsor auf GitHub](https://github.com/sponsors/Ebenhoeh80)
- [Über PayPal spenden](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
- [Buy me a Coffee](https://buymeacoffee.com/daneben)
