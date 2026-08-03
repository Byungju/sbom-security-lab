# SBOM 구성요소

NTIA(미국 통신정보관리청)는 SBOM이 최소한으로 포함해야 할 필드를 정의했다.

## NTIA 최소 필수 필드

| 필드 | 설명 | 예시 |
|------|------|------|
| Supplier Name | 컴포넌트 공급자/제조사 | `Apache Software Foundation` |
| Component Name | 컴포넌트 이름 | `log4j-core` |
| Version | 정확한 버전 문자열 | `2.17.1` |
| Other Unique Identifiers | 고유 식별자 | CPE, PURL |
| Dependency Relationship | 의존성 관계 | `DEPENDS_ON`, `CONTAINS` |
| Author of SBOM Data | SBOM 생성자 | 도구명 또는 담당자 |
| Timestamp | SBOM 생성 시각 | `2024-01-15T09:00:00Z` |

## 식별자 체계

### PURL (Package URL)

패키지를 표준화된 방식으로 식별하는 URI 형식이다. 생태계별 패키지 관리자를 일관되게 표현할 수 있어 가장 널리 쓰인다.

```
pkg:<type>/<namespace>/<name>@<version>?<qualifiers>#<subpath>
```

```
pkg:npm/%40angular/core@13.3.0
pkg:pypi/django@4.2.1
pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1
pkg:docker/debian@sha256:abc123
pkg:github/pallets/flask@2.3.0
```

### CPE (Common Platform Enumeration)

NIST가 관리하는 식별자로 CVE 데이터베이스와 직접 연동된다. 취약점 매칭에 중요하다.

```
cpe:2.3:<part>:<vendor>:<product>:<version>:...
```

```
cpe:2.3:a:apache:log4j:2.14.1:*:*:*:*:*:*:*
cpe:2.3:a:python:python:3.11.0:*:*:*:*:*:*:*
```

> PURL은 패키지 관리자 기반 식별에 강하고, CPE는 CVE 매칭에 강하다. 둘 다 포함하는 것이 권장된다.

## 의존성 관계 유형

```
DESCRIBES        SBOM이 설명하는 대상 컴포넌트
CONTAINS         컴포넌트 A가 B를 포함 (번들링)
DEPENDS_ON       컴포넌트 A가 B에 의존 (런타임)
DEV_DEPENDENCY   개발/빌드 시에만 필요한 의존성
OPTIONAL         선택적 의존성
```

## 컴포넌트 유형

| 유형 | 설명 |
|------|------|
| Library | 재사용 가능한 코드 라이브러리 |
| Framework | 애플리케이션 구조를 제공하는 프레임워크 |
| Application | 독립 실행 가능한 애플리케이션 |
| Container | 컨테이너 이미지 |
| Device | 하드웨어 디바이스 |
| Firmware | 펌웨어 |
| File | 개별 파일 |

## 선택적 확장 필드

NTIA 최소 필드 외에 보안·컴플라이언스 목적으로 자주 추가되는 필드다.

- **License**: SPDX 라이선스 식별자 (예: `Apache-2.0`, `MIT`)
- **Copyright**: 저작권 표기
- **Hash**: SHA-256, SHA-512 등 컴포넌트 해시값
- **Download Location**: 원본 소스 다운로드 URL
- **Home Page**: 프로젝트 공식 페이지
- **Source Repository**: 소스코드 저장소 URL
- **Vulnerability**: 알려진 취약점 참조 (CVE ID)

## 관련 문서

- [SBOM이란](01-what-is-sbom.md)
- [SBOM 생애주기](03-lifecycle.md)
- [SPDX 표준](../standards/02-spdx.md)
- [CycloneDX 표준](../standards/03-cyclonedx.md)
