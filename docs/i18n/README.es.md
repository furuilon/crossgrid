# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

CrossGrid consulta qué sistemas operativos declara un proyecto Python y en cuáles los archivos de GitHub Actions indican que se ejecutan pruebas. El informe también señala omisiones de pruebas por plataforma y determinados usos del código que conviene revisar. El análisis se realiza sin ejecutar el proyecto examinado.

## Instalación

Se necesita Python 3.11 o posterior. La instalación desde el código fuente incluye PyYAML 6.x.

```console
python -m pip install .
crossgrid --version
```

## Escanear un proyecto

Abre PowerShell en la raíz del proyecto que quieras analizar. El ejemplo incluye Windows y Linux en el ámbito del análisis y deja los informes fuera del proyecto, en una carpeta temporal nueva.

```powershell
$reports = Join-Path $env:TEMP ("crossgrid-report-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $reports | Out-Null
crossgrid . --platform windows --platform linux --html (Join-Path $reports 'report.html') --sarif (Join-Path $reports 'report.sarif')
```

Abre `report.html` en el navegador o importa `report.sarif` en una herramienta compatible con SARIF 2.1.0. Cada observación indica la ubicación, el identificador de regla y el motivo. Usa `--json` para guardar también el informe en JSON. Los archivos existentes se conservan salvo que pidas expresamente reemplazarlos con `--overwrite`.

## Interpretar el resultado

El código `0` indica que no se alcanzó el umbral elegido con `--fail-on`. El código `1` indica que alguna observación alcanzó ese umbral y el `2` indica un error de entrada o salida. El umbral predeterminado es `error`. Puedes elegir `--fail-on warning` si el proceso de CI también debe detenerse ante advertencias.

El analizador lee declaraciones estáticas de `pyproject.toml` o `setup.cfg` y admite un conjunto limitado de matrices y condiciones. Un ejecutor visible en la configuración solo indica que existe una ruta de pruebas. Para comprobar compatibilidad, consulta ejecuciones reales en cada sistema. Revisa si los informes contienen rutas o fragmentos de archivos que no quieras compartir.

[Licencia MIT](../../LICENSE) · [Contribuir](../../CONTRIBUTING.md) · [Reglas y alcance](../../README.md#current-rules)
