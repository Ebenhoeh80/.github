# Ebenhoeh80/.github

[![Patrocinar en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · Español


Archivos comunitarios comunes y workflows reutilizables para mis integraciones de Home Assistant
([welock-bluetooth](https://github.com/Ebenhoeh80/welock-bluetooth),
[zte-h186](https://github.com/Ebenhoeh80/zte-h186),
[ha-maxcube](https://github.com/Ebenhoeh80/ha-maxcube), …).

GitHub usa estos archivos como **valores predeterminados** para cada repositorio de esta cuenta que no tenga su propia copia: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `FUNDING.yml` y las plantillas de issues en `ISSUE_TEMPLATE/`. Un repositorio puede seguir sobrescribir cualquiera de ellos.

## Workflow reutilizable: zip de release

`.github/workflows/release-zip.yml` crea el zip de release de HACS, comprueba que la etiqueta coincide con la versión en `manifest.json`, y crea o actualiza la release de GitHub con la sección correspondiente de `CHANGELOG.md` y el zip adjunto.

Uso desde un repositorio (`.github/workflows/release-zip.yml`):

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

El zip contiene los archivos de la integración en su raíz (lo que HACS espera con `zip_release`), y `hacs.json` necesita `"zip_release": true` y `"filename": "<domain>.zip"`.

Las versiones de este workflow tienen etiquetas (`v1`, …); los llamadores fijan una etiqueta mayor.

## GitHub Sponsors (preparado, no activo)

[GITHUB-SPONSORS.md](GITHUB-SPONSORS.md) (inglés y alemán) contiene los textos del perfil, los niveles sugeridos y los pasos para la configuración única. `tools/activate_sponsors.py` añade el botón de Sponsor al archivo de financiación y a los README de los repositorios una vez que GitHub haya aprobado el perfil.

## Apoyo

Si este proyecto te ahorra tiempo o te ayuda, puedes apoyar el desarrollo continuo:

- [Patrocinar en GitHub](https://github.com/sponsors/Ebenhoeh80)
- [Donar con PayPal](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
- [Buy me a Coffee](https://buymeacoffee.com/daneben)
