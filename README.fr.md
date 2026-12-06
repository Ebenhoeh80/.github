# Ebenhoeh80/.github

[![Sponsoriser sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

[English](README.md) · [Deutsch](README.de.md) · Français · [Español](README.es.md)


Fichiers communautaires communs et workflows réutilisables pour mes intégrations Home Assistant
([welock-bluetooth](https://github.com/Ebenhoeh80/welock-bluetooth),
[zte-h186](https://github.com/Ebenhoeh80/zte-h186),
[ha-maxcube](https://github.com/Ebenhoeh80/ha-maxcube), …).

GitHub utilise ces fichiers comme **valeurs par défaut** pour chaque dépôt de ce compte qui n'a pas sa propre copie : `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `FUNDING.yml` et les modèles d'issues dans `ISSUE_TEMPLATE/`. Un dépôt peut toujours remplacer chacun d'eux.

## Workflow réutilisable : zip de release

`.github/workflows/release-zip.yml` construit le zip de release HACS, vérifie que le tag correspond à la version dans `manifest.json`, et crée ou met à jour la release GitHub avec la section correspondante de `CHANGELOG.md` et le zip joint.

Utilisation depuis un dépôt (`.github/workflows/release-zip.yml`) :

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

Le zip contient les fichiers de l'intégration à sa racine (ce que HACS attend avec `zip_release`), et `hacs.json` nécessite `"zip_release": true` et `"filename": "<domain>.zip"`.

Les versions de ce workflow sont taguées (`v1`, …) ; les appelants épinglent un tag majeur.

## GitHub Sponsors (préparé, non actif)

[GITHUB-SPONSORS.md](GITHUB-SPONSORS.md) (anglais et allemand) contient les textes du profil, les niveaux suggérés et les étapes de la configuration unique. `tools/activate_sponsors.py` ajoute le bouton Sponsor au fichier de financement et aux README des dépôts une fois que GitHub a approuvé le profil.

## Soutien

Si ce projet vous fait gagner du temps ou vous aide, vous pouvez soutenir le développement continu :

- [Sponsoriser sur GitHub](https://github.com/sponsors/Ebenhoeh80)
- [Faire un don via PayPal](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
- [Buy me a Coffee](https://buymeacoffee.com/daneben)
