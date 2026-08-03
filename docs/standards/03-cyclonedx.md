# CycloneDX

## 개요

CycloneDX는 OWASP(Open Web Application Security Project)가 관리하는 SBOM 표준으로, 보안 분석과 공급망 리스크 관리에 최적화되어 있다. 2017년에 처음 릴리스되었으며 현재 가장 빠르게 성장하는 SBOM 표준이다.

- 공식 사이트: https://cyclonedx.org
- 최신 버전: CycloneDX 1.6
- 스펙 저장소: https://github.com/CycloneDX/specification

## 지원 포맷

| 포맷 | 확장자 | 특징 |
|------|--------|------|
| JSON | `.cdx.json` | 가장 널리 사용, 도구 호환성 최고 |
| XML | `.cdx.xml` | 엔터프라이즈 시스템 호환 |
| Protobuf | `.cdx.bin` | 고성능 바이너리 직렬화 |

## 문서 구조

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "serialNumber": "urn:uuid:...",
  "version": 1,
  "metadata": { },
  "components": [ ],
  "services": [ ],
  "dependencies": [ ],
  "vulnerabilities": [ ],
  "compositions": [ ]
}
```

| 섹션 | 설명 |
|------|------|
| metadata | SBOM 메타데이터, 도구 정보, 대상 컴포넌트 |
| components | 소프트웨어 컴포넌트 목록 |
| services | 외부 서비스·API 목록 (SPDX에 없는 기능) |
| dependencies | 컴포넌트 간 의존성 그래프 |
| vulnerabilities | 취약점 정보 (CVE 등) |
| compositions | SBOM 완전성 수준 표현 |

## 예시 (JSON 포맷)

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "serialNumber": "urn:uuid:3e671687-395b-41f5-a30f-a58921a69b79",
  "version": 1,
  "metadata": {
    "timestamp": "2024-01-15T09:00:00Z",
    "tools": [
      {
        "vendor": "anchore",
        "name": "syft",
        "version": "1.0.0"
      }
    ],
    "component": {
      "type": "application",
      "name": "my-app",
      "version": "1.0.0"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "log4j-core",
      "version": "2.17.1",
      "purl": "pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1",
      "cpe": "cpe:2.3:a:apache:log4j:2.17.1:*:*:*:*:*:*:*",
      "licenses": [
        { "license": { "id": "Apache-2.0" } }
      ],
      "hashes": [
        { "alg": "SHA-256", "content": "9a3e9a609e4e6d4f..." }
      ]
    }
  ]
}
```

## CycloneDX만의 특화 기능

### VEX (Vulnerability Exploitability eXchange)

CVE가 발견되었을 때 해당 취약점이 실제로 자신의 제품에 영향을 주는지 여부를 명시할 수 있다. 단순히 컴포넌트가 포함된다는 사실 외에, 실제 익스플로잇 가능성 컨텍스트를 제공한다.

```json
{
  "vulnerabilities": [
    {
      "id": "CVE-2021-44228",
      "source": { "name": "NVD", "url": "https://nvd.nist.gov/vuln/detail/CVE-2021-44228" },
      "ratings": [
        { "source": { "name": "NVD" }, "score": 10.0, "severity": "critical", "method": "CVSSv3" }
      ],
      "analysis": {
        "state": "not_affected",
        "justification": "code_not_reachable",
        "detail": "JNDI lookup feature is disabled in our configuration"
      },
      "affects": [
        { "ref": "urn:cdx:3e671687.../1#log4j-core" }
      ]
    }
  ]
}
```

VEX 상태값:
- `exploitable`: 취약점이 실제로 악용 가능
- `in_triage`: 분석 중
- `not_affected`: 영향 없음
- `false_positive`: 오탐
- `resolved`: 수정 완료
- `resolved_with_pedigree`: 패치 이력과 함께 수정 완료

### 컴포넌트 유형 확장

SPDX 대비 더 다양한 대상을 표현할 수 있다.

```
application     독립 실행 애플리케이션
library         재사용 가능한 라이브러리
framework       프레임워크
container       컨테이너 이미지
device          하드웨어 디바이스
firmware        펌웨어
file            개별 파일
machine-learning-model  ML 모델 (1.5+)
data            데이터셋 (1.5+)
```

### SBOM 완전성(Compositions)

SBOM이 얼마나 완전한지를 명시할 수 있다.

```
complete        모든 컴포넌트가 열거됨
incomplete      일부 컴포넌트 누락
incomplete_first_party_only  1st-party만 완전
unknown         완전성 불명
```

## 버전별 주요 변화

| 버전 | 주요 추가 |
|------|-----------|
| 1.2 | 서비스(services), VEX 기본 지원 |
| 1.3 | 컴포지션(compositions), 외부 참조 강화 |
| 1.4 | VEX 정식 지원, 취약점 상세 |
| 1.5 | ML 모델, 데이터셋, CBOM(암호화 BOM) |
| 1.6 | 서명(attestations), 증거(evidence) 강화 |

## 관련 도구

| 도구 | 용도 |
|------|------|
| Syft | SBOM 생성 |
| cdxgen | 다양한 언어 생태계 지원 생성 도구 |
| Trivy | SBOM 생성 + 취약점 스캔 |
| grype | CycloneDX SBOM 소비하여 취약점 매칭 |
| cyclonedx-cli | 검증, 변환, 병합 CLI 도구 |

## 관련 문서

- [표준 개요 및 비교](01-overview.md)
- [SPDX](02-spdx.md)
