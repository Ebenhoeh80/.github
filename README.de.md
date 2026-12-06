# Ebenhoeh80/.github

Gemeinsame Community-Health-Dateien und wiederverwendbare Workflows für meine Home-Assistant-Integrationen
([welock-bluetooth](https://github.com/Ebenhoeh80/welock-bluetooth),
[zte-h186](https://github.com/Ebenhoeh80/zte-h186),
[ha-maxcube](https://github.com/Ebenhoeh80/ha-maxcube), …).

GitHub verwendet diese Dateien als **Standard** für jedes Repository dieses Kontos, das keine eigene Kopie besitzt:
`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `FUNDING.yml` und die
Issue-Vorlagen in `ISSUE_TEMPLATE/`. Ein Repository kann jede dieser Dateien dennoch überschreiben.

## Wiederverwendbarer Workflow: Release-Zip

`.github/workflows/release-zip.yml` erstellt die HACS-Release-Zip, prüft, ob der Tag zur Version in `manifest.json` passt, und erstellt oder aktualisiert das GitHub-Release mit dem passenden `CHANGELOG.md`-Abschnitt und der angehängten Zip.

Verwendung aus einem Repository (`.github/workflows/release-zip.yml`):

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

Die Zip enthält die Integrationsdateien an ihrer Wurzel (was HACS bei `zip_release` erwartet), und `hacs.json` benötigt `"zip_release": true` und `"filename": "<domain>.zip"`.

Versionen dieses Workflows sind getaggt (`v1`, …); Aufrufer pinnen ein Major-Tag.

## GitHub Sponsors (aktiv)

[SPONSORS-CONTENT.md](SPONSORS-CONTENT.md) enthält die finalen Copy-Paste-Profiltexte (Englisch und Deutsch), Stufen und Ziel. [GITHUB-SPONSORS.md](GITHUB-SPONSORS.md) bewahrt Hintergrund und Einrichtungsprinzipien. `tools/activate_sponsors.py` fügt den Sponsor-Button und den `FUNDING.yml`-Eintrag zu den Repositories hinzu.

## ❤️ Dieses Projekt unterstützen

<div align="center">

**Ich pflege diese gemeinsamen Community-Dateien und Workflows in meiner Freizeit und trage die laufenden Kosten selbst.**

Sponsoring ist freiwillig und begründet keinen Anspruch auf Support, Funktionen oder Antwortzeiten. Jeder Beitrag, egal wie klein, hilft. Vielen Dank! 🙏

<a href="https://github.com/sponsors/Ebenhoeh80">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" height="42">
</a>
<a href="https://www.paypal.com/pool/9p84qTHCFr?sr=wccr">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Donate%20via%20PayPal-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" height="42">
</a>
<a href="https://buymeacoffee.com/daneben">
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>
