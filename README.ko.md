# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**AI 에이전트를 위한 이식 가능하고 결정론적이며 기본 거부(fail-closed) 방식의 거버넌스 규칙.**

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

Beta · Apache-2.0 · Python 3.11~3.13 · 최신 버전: [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## 개요

AgentPolicyPack은 AI 에이전트 거버넌스 규칙을 한 번 정의하고, 모델·프레임워크·제공자·배포 환경을 넘나들며 테스트하고 가져갈 수 있게 해 줍니다. 벤더 중립적인 정책 번들 형식, 기본 거부 방식의 평가기, 정책 테스트, 시뮬레이션, 비교, Python API와 CLI(`agentpolicy`)를 제공합니다. 결정만 반환하며 실제 집행은 외부 시스템이 담당합니다.

이 프로젝트는 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 생태계의 일부이며 단독으로도 사용할 수 있습니다. Linux of AI는 독립 오픈소스 프로젝트로, Linux Foundation과 제휴, 보증, 후원 관계가 없습니다.

## 기능

- 안전한 파서로 읽는 YAML·JSON 정책 번들. 알 수 없는 필드를 거부하고 YAML 앵커, 별칭, 명시적 태그를 허용하지 않습니다
- 주체, 동작, 리소스, 도구, 모델, 제공자, 환경 기준의 대상 매칭과 중첩 깊이가 제한된 구조화 조건 언어
- 충돌 해결 전략: `deny_overrides`(기본값), `allow_overrides`, `first_applicable`, `highest_priority`, `only_one_applicable`
- 효과: `allow`, `deny`, `require_review`, `limit`, `redact`, `log_only`. 의무(obligations)와 가장 엄격한 한도 집계, 비용은 정확한 `Decimal`로 처리
- 결정론적인 정규화, 다이제스트, 결정 ID, 보고서
- 내장 정책 테스트와 커버리지, 오프라인 일괄 시뮬레이션, 두 번들의 비교, 보수적인 변경 분류(완화, 강화, 호환성 파괴 가능, 정보성)

## 설치

```bash
python -m pip install agentpolicypack
```

## 빠른 시작

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## 한계

- 정책 결정은 외부 시스템이 집행해야 합니다. 호출자는 `Decision.effective_decision` 또는 `Decision.allowed`를 기준으로 허용 여부를 판단하세요.
- ID 제공자 연동, 비밀 관리, 네트워크 방화벽, OS 샌드박스를 제공하지 않습니다.
- 정책은 모델의 동작을 보장하지 않으며 법적·규제 인증이 아닙니다.
- 사용자 정의 의무는 보존되지만 실행되지는 않습니다.
- 변경 분류는 규칙 기반이며 보수적입니다. 정책 테스트 커버리지는 코드 커버리지가 아닙니다.
- 1.0 이전에 번들 형식이 바뀔 수 있습니다.

## 보안

공개된 보안 권고가 없습니다.

취약점은 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 전체 문서 (영어)

명령어, 설정, API, 전체 한계 목록은 영어 [README](README.md)를 참고하세요.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다.
