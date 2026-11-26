# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

CrossGrid relève les systèmes d’exploitation déclarés par un projet Python et cherche les environnements de test correspondants dans ses workflows GitHub Actions. Il signale aussi les tests ignorés selon la plateforme et quelques usages du code à examiner. L’analyse reste statique et n’exécute pas le projet inspecté.

## Installation

Utilisez Python 3.11 ou une version ultérieure. En installant CrossGrid depuis les sources, pip installe aussi PyYAML 6.x.

```console
python -m pip install .
crossgrid --version
```

## Analyser un projet

Ouvrez PowerShell à la racine du projet à analyser. L’exemple inclut Windows et Linux dans le périmètre et écrit les rapports dans un nouveau dossier temporaire, hors du dépôt.

```powershell
$reports = Join-Path $env:TEMP ("crossgrid-report-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $reports | Out-Null
crossgrid . --platform windows --platform linux --html (Join-Path $reports 'report.html') --sarif (Join-Path $reports 'report.sarif')
```

Ouvrez `report.html` dans un navigateur ou importez `report.sarif` dans un outil compatible avec SARIF 2.1.0. Chaque observation donne la règle, l’emplacement et les éléments qui la motivent. Utilisez `--json` pour enregistrer également le rapport au format JSON. Les rapports existants sont préservés sauf demande explicite avec `--overwrite`.

## Lire les résultats

Le code de sortie `0` indique qu’aucune observation n’atteint le seuil choisi avec `--fail-on`. Le code `1` indique que le seuil est atteint et le code `2` signale une erreur d’entrée ou de sortie. Le seuil est `error` par défaut. Utilisez `--fail-on warning` si les avertissements doivent également interrompre le CI.

L’outil lit les déclarations statiques de `pyproject.toml` ou de `setup.cfg` et reconnaît un ensemble limité de matrices et de conditions. La présence d’un environnement de test dans un workflow indique une configuration. Pour confirmer la compatibilité, consultez les résultats des tests sur chaque système. Contrôlez les chemins et les extraits de code avant de diffuser un rapport.

[Licence MIT](../../LICENSE) · [Contribuer](../../CONTRIBUTING.md) · [Règles analysées](../../README.md#current-rules)
