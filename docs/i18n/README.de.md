# CrossGrid

CrossGrid vergleicht die Betriebssysteme, die ein Python-Projekt in seinen Metadaten angibt, mit den erkennbaren Test-Runnern in GitHub Actions. Der Bericht zeigt außerdem einfache plattformabhängige Testausnahmen und ausgewählte Stellen im Quellcode, etwa einen Textdateizugriff ohne explizite Zeichenkodierung.

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [Mitwirken](../../CONTRIBUTING.md)

## Installation

Python 3.11 oder neuer ist erforderlich. Installiere CrossGrid im Quellverzeichnis in einer virtuellen Umgebung. Dabei wird auch PyYAML 6.x installiert.

```console
python -m pip install .
crossgrid --version
```

## Ein Projekt prüfen

Wechsle in das Python-Projekt, das du prüfen möchtest. Die folgende Variante schreibt die Berichte in den übergeordneten Ordner. Die drei Zieldateien müssen beim ersten Lauf frei sein.

```console
crossgrid . --html ../crossgrid-report.html --json ../crossgrid-report.json --sarif ../crossgrid-report.sarif
```

Fehlen eindeutige Metadaten zum unterstützten Betriebssystem, kannst du die gewünschten Plattformen angeben.

```console
crossgrid . --platform windows --platform linux
```

CrossGrid liest statische Klassifizierungen aus `pyproject.toml` und gegebenenfalls `setup.cfg`. Es untersucht Quelltext und Workflow-Dateien, ohne Projektcode oder Tests auszuführen. Ein erkannter Runner belegt, dass ein Workflow ihn nennt. Ob die Tests auf diesem Runner erfolgreich waren, steht im jeweiligen Actions-Lauf.

## Den Bericht lesen

- `CG901` meldet fehlende Runner-Hinweise für ein Betriebssystem im angegebenen Geltungsbereich.
- `CG906` kennzeichnet unbekannte Abdeckung, etwa bei einer Matrix außerhalb des Analyseumfangs.
- Quellcode-Hinweise wie `CG201` geben Datei und Zeile für die manuelle Prüfung an.

Der Standard `--fail-on error` liefert `0`, wenn die Prüfung erfolgreich abläuft und kein Befund die Fehlerschwelle erreicht. Mit `--fail-on warning` oder `--fail-on review` wird die Schwelle abgesenkt. Ein Befund an oder über der Schwelle liefert `1`, ein Eingabe- oder Ausgabefehler `2`.

## Grenzen

Die Regeln decken ausgewählte Python-APIs, einfache Testmarker und direkt erkennbare Actions-Runner ab. Komplexe Ausdrücke, wiederverwendete Workflows und tatsächliche Plattformkompatibilität brauchen eine gesonderte Prüfung.

Berichte können interne Dateipfade und Ausschnitte aus dem Quellcode offenlegen. Prüfe sie vor dem Teilen. Vorhandene Berichte benötigen zum Ersetzen `--overwrite`. Scan-Eingaben und Verwaltungsdateien von Git bleiben als Ausgabeziele gesperrt.

[Regeln und Eingabegrenzen](../../README.md#inputs-and-limits) · [MIT-Lizenz](../../LICENSE)
