# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [기여 안내](../../CONTRIBUTING.md)

Python 프로젝트가 지원한다고 선언한 운영체제와 GitHub Actions의 테스트 러너를 비교합니다. 플랫폼에 따라 테스트를 건너뛰는 조건이나 특정 운영체제에만 있는 API처럼 소스에서 검토할 위치도 함께 표시합니다.

## 설치

Python 3.11 이상이 필요합니다. CrossGrid 소스 디렉터리에서 실행하면 PyYAML도 함께 설치됩니다.

```console
python -m pip install .
crossgrid --version
```

## 프로젝트 점검

검사할 Python 프로젝트의 루트 디렉터리에서 실행합니다.

```console
crossgrid . --html crossgrid.html --json crossgrid.json --sarif crossgrid.sarif
```

지원 운영체제 선언이 없다면 `crossgrid . --platform windows --platform linux`로 비교 대상을 직접 지정할 수 있습니다. 보고서마다 서로 다른 경로를 사용하세요. 기본 설정은 기존 보고서를 덮어쓰지 않으므로 다시 실행할 때는 새 파일명을 지정할 수 있습니다. 공유 전에는 파일 이름과 검출 근거에 공개할 수 없는 내용이 담겨 있는지 확인하세요.

- `0`: `--fail-on` 기준에 해당하는 항목이 없습니다.
- `1`: 기준에 해당하는 항목이 있습니다. 기본값은 `error`이며 `warning` 또는 `review`로 바꿀 수 있습니다.
- `2`: 입력을 읽거나 보고서를 저장하는 중 오류가 발생했습니다.

파일을 분석할 때 대상 코드나 워크플로는 실행하지 않습니다. 러너가 보인다는 것은 테스트 설정을 찾았다는 뜻입니다. 복잡한 매트릭스 식이나 재사용 워크플로는 분석 범위에서 빠질 수 있습니다. 실제 호환성은 대상 운영체제에서 테스트해 확인하세요.

[MIT 라이선스](../../LICENSE)를 따릅니다.
