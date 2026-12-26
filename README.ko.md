# Engineering Standards

**한국어** · [English](README.md)

> GitHub Actions를 쓰는 저장소를 위한 공용 Pull Request 점검입니다. 재사용 가능한 "engineering policy observation" 워크플로를 제공합니다.

![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF)
![Reusable workflow](https://img.shields.io/badge/workflow-reusable-lightgrey)
![Linter](https://img.shields.io/badge/lint-actionlint-informational)

## 동작

재사용 워크플로 `.github/workflows/policy-observation.yml`은 추가·수정된 후보 워크플로 파일에 깨끗한 설정으로 `actionlint`를 실행하고, CI 정의·저장소 정책·검증 입력의 변경을 작업 요약에 보고합니다. PR 병합 트리를 기준 부모와 비교합니다.

- lint 위반은 점검을 **실패**시킵니다.
- 목록에 있는 검토 경로가 바뀌면 검토를 요청하지만 **실패시키지 않습니다**.

## 구조

```mermaid
flowchart LR
  pr[사용 저장소의 Pull Request] --> caller[호출 워크플로<br/>pull_request · contents: read]
  caller -- "uses: ...policy-observation.yml@고정 SHA<br/>with: profile" --> wf[재사용 워크플로<br/>이 저장소]
  wf --> lint[변경된 워크플로 actionlint]
  wf --> paths[프로필별 검토 경로 분류]
  lint --> summary[작업 요약]
  paths --> summary
```

## 사용법

조건 없는 `pull_request` 워크플로에서 `contents: read` 권한으로 호출하고, 재사용 워크플로는 검토된 전체 커밋 SHA로 고정합니다. 저장소의 빌드 스택에 맞는 프로필을 고릅니다.

| 프로필 | 추가 검토 경로 |
| --- | --- |
| `windows-dotnet-node` | PowerShell 검증, .NET·Node 빌드 입력, 계약, 테스트 |
| `mixed-native-dotnet` | 네이티브/.NET 빌드 입력, 컨테이너 정의, 생성기, 테스트 |
| `dds-contract` | DDS 스키마, 생성 인터페이스, SDK 빌드 정의, 테스트 |
| `offline-packaging` | 빌드, 매니페스트, 패키지 검증, 컨테이너 정의 |
| `standard` | 공통 의존성, 빌드, 설정, 테스트 입력 |
| `standards` | 이 저장소의 문서 |

기존의 필수 빌드·테스트 점검은 유지하며, 이 점검을 병합 필수로 할지는 각 저장소가 정합니다. Actions를 선택 허용한 비공개 저장소는 `.github/workflows/engineering-policy.yml`에 바이트 단위로 같은 로컬 사본을 두면 허용 목록을 넓히지 않고 호출할 수 있습니다.

## 검토와 적용

워크플로 참조 갱신은 Pull Request로 올리고, 기존 필수 점검과 새 observation이 후보에 대해 모두 실행되는지 확인한 뒤 작업 요약의 프로필·검토 건수를 읽고 병합합니다. 되돌릴 때는 PR로 호출부를 제거한 다음 호출부가 사라지면 Actions 허용 목록에서 이전 참조를 제거합니다. 업그레이드 중에는 이전·새 참조를 함께 허용합니다.

## 요구 환경

Actions가 켜진 GitHub 저장소. 로컬 도구는 필요 없으며 `actionlint`는 워크플로 안에서 실행됩니다.

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다.
