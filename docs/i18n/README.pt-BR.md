# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

O CrossGrid lê os sistemas operacionais declarados por um projeto Python e identifica onde os workflows do GitHub Actions parecem executar testes. O relatório também aponta testes ignorados por plataforma e alguns trechos do código que merecem revisão. A análise é estática e não executa o projeto inspecionado.

## Instalação

Use Python 3.11 ou posterior. Ao instalar a partir do código-fonte, o pip instala também o PyYAML 6.x.

```console
python -m pip install .
crossgrid --version
```

## Analisar um projeto

Abra o PowerShell na raiz do projeto a ser analisado. O exemplo coloca Windows e Linux no escopo e grava os relatórios em uma nova pasta temporária, fora do repositório.

```powershell
$reports = Join-Path $env:TEMP ("crossgrid-report-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $reports | Out-Null
crossgrid . --platform windows --platform linux --html (Join-Path $reports 'report.html') --sarif (Join-Path $reports 'report.sarif')
```

Abra `report.html` no navegador ou importe `report.sarif` em uma ferramenta compatível com SARIF 2.1.0. Cada apontamento informa a localização, a regra e a evidência usada. Para exportar também em JSON, use `--json`. Arquivos existentes só são substituídos quando você passa `--overwrite`.

## Interpretar o resultado

O código `0` indica que nenhum apontamento atingiu o limite escolhido com `--fail-on`. O código `1` indica que algum apontamento atingiu o limite e o `2` indica erro de entrada ou de saída. O limite padrão é `error`. Use `--fail-on warning` se os avisos também precisarem interromper o CI.

A leitura de `pyproject.toml`, `setup.cfg` e workflows está limitada a declarações estáticas e a padrões de teste reconhecidos. Um runner identificado indica que o workflow prevê a execução. Consulte os resultados reais em cada plataforma para confirmar a compatibilidade. Confira os caminhos e possíveis trechos do projeto antes de compartilhar o relatório.

[Licença MIT](../../LICENSE) · [Como contribuir](../../CONTRIBUTING.md) · [Regras analisadas](../../README.md#current-rules)
