# NTIA SBOM 최소 요소

## 개요

NTIA(National Telecommunications and Information Administration, 미국 통신정보관리청)는 EO 14028 후속 조치로 2021년 7월 **"The Minimum Elements For a Software Bill of Materials (SBOM)"** 문서를 발간했다. 이 문서는 SBOM이 실질적인 보안·투명성 도구로 기능하려면 최소한 무엇을 담아야 하는지를 정의한다.

- 문서명: The Minimum Elements For a Software Bill of Materials (SBOM)
- 발간: 2021년 7월 12일
- 발간 기관: NTIA (U.S. Department of Commerce)
- 근거: EO 14028 섹션 4(e)

> "최소 요소"는 바닥선(floor)이다. 이것만 충족하면 충분하다는 의미가 아니라, 이것을 충족하지 못하면 SBOM으로 인정할 수 없다는 기준이다.

---

## 3대 구성 영역

NTIA는 SBOM 최소 요소를 세 가지 영역으로 구분한다.

```
1. 데이터 필드 (Data Fields)
   각 컴포넌트에 포함되어야 할 정보 항목

2. 자동화 지원 (Automation Support)
   기계가 읽고 처리할 수 있는 포맷 요건

3. 관행 및 프로세스 (Practices and Processes)
   SBOM을 운영하는 방식에 관한 요건
```

---

## 1. 데이터 필드 (7개 필수 항목)

### 1) Supplier Name — 공급자명

컴포넌트를 만들거나 정의한 주체의 이름.

| 항목 | 설명 |
|------|------|
| 목적 | 컴포넌트 출처 파악, 공급자 연락 및 책임 추적 |
| 형식 | 자유 텍스트 (조직명 또는 개인명) |
| 예시 | `Apache Software Foundation`, `Google LLC`, `pallets` |
| 주의 | 패키지 관리자 내 네임스페이스(예: npm `@angular`)도 공급자로 활용 가능 |

```
# SPDX 표현
PackageSupplier: Organization: Apache Software Foundation

# CycloneDX 표현
"supplier": { "name": "Apache Software Foundation" }
```

---

### 2) Component Name — 컴포넌트명

컴포넌트의 공식 이름. 공급자가 정의한 이름을 사용해야 한다.

| 항목 | 설명 |
|------|------|
| 목적 | 컴포넌트 식별의 기본 |
| 형식 | 공급자가 부여한 정식 명칭 |
| 예시 | `log4j-core`, `django`, `react`, `openssl` |
| 주의 | 별칭(alias)이 아닌 공식명 사용 권고 |

```
# SPDX 표현
PackageName: log4j-core

# CycloneDX 표현
"name": "log4j-core"
```

---

### 3) Version of the Component — 컴포넌트 버전

컴포넌트의 정확한 버전 문자열.

| 항목 | 설명 |
|------|------|
| 목적 | 취약점 매칭의 핵심. 버전 없이는 CVE 영향 여부 판단 불가 |
| 형식 | Semantic Versioning 또는 공급자 정의 버전 체계 |
| 예시 | `2.17.1`, `4.2.1`, `1.0.0-beta.3`, `2024-01-15` |
| 주의 | `latest`, `*`, `unknown` 같은 모호한 값은 피해야 함 |

```
# SPDX 표현
PackageVersion: 2.17.1

# CycloneDX 표현
"version": "2.17.1"
```

> 버전이 특정되지 않으면 CVE 데이터베이스와 매칭할 수 없다. SBOM의 보안 가치가 여기서 결정된다.

---

### 4) Other Unique Identifiers — 기타 고유 식별자

이름과 버전 외에 컴포넌트를 전역적으로 고유하게 식별할 수 있는 추가 식별자.

| 식별자 | 용도 | 예시 |
|--------|------|------|
| PURL | 패키지 관리자 기반 식별, 도구 연동 | `pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1` |
| CPE | CVE/NVD 데이터베이스 매칭 | `cpe:2.3:a:apache:log4j:2.17.1:*:*:*:*:*:*:*` |
| SWID Tag ID | 소프트웨어 자산 관리 시스템 연동 | `apache.org-log4j-core-2.17.1` |

```
# SPDX 표현
ExternalRef: SECURITY cpe23Type cpe:2.3:a:apache:log4j:2.17.1:*:*:*:*:*:*:*
ExternalRef: PACKAGE-MANAGER purl pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1

# CycloneDX 표현
"purl": "pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1",
"cpe": "cpe:2.3:a:apache:log4j:2.17.1:*:*:*:*:*:*:*"
```

> PURL과 CPE 중 하나만 요구하지만, 둘 다 포함하면 도구 호환성과 CVE 매칭 정확도가 높아진다.

---

### 5) Dependency Relationship — 의존성 관계

컴포넌트 간의 관계를 명시. 단순 목록이 아닌 그래프 구조를 표현한다.

| 항목 | 설명 |
|------|------|
| 목적 | 컴포넌트가 어떻게 연결되어 있는지 파악. 영향 범위 분석에 필수 |
| 표현 방식 | 상위 컴포넌트가 하위 컴포넌트를 포함/의존하는 관계 |

주요 관계 유형:

| 관계 | SPDX | CycloneDX | 설명 |
|------|------|-----------|------|
| 포함 | `CONTAINS` | `dependsOn` | A가 B를 직접 포함(번들링) |
| 의존 | `DYNAMIC_LINK` | `dependsOn` | A가 런타임에 B를 필요로 함 |
| 정적 링크 | `STATIC_LINK` | `dependsOn` | 빌드 시 B가 A에 포함됨 |
| 설명 대상 | `DESCRIBES` | metadata.component | SBOM이 설명하는 루트 컴포넌트 |
| 개발 전용 | `DEV_TOOL_OF` | (type 필드로 표현) | 빌드·테스트에만 사용 |

```json
// CycloneDX 의존성 표현
"dependencies": [
  {
    "ref": "pkg:maven/com.example/my-app@1.0.0",
    "dependsOn": [
      "pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1",
      "pkg:maven/com.fasterxml.jackson.core/jackson-databind@2.14.0"
    ]
  }
]
```

---

### 6) Author of SBOM Data — SBOM 데이터 작성자

SBOM 문서 자체를 생성한 주체. 소프트웨어의 공급자와 다를 수 있다.

| 항목 | 설명 |
|------|------|
| 목적 | SBOM의 신뢰성 및 책임 소재 파악 |
| 형식 | 도구명 + 버전, 또는 조직명 + 담당자 이메일 |
| 예시 (도구) | `Tool: syft-1.0.0`, `Tool: trivy-0.48.0` |
| 예시 (사람) | `Organization: Example Corp (security@example.com)` |

```
# SPDX 표현
Creator: Tool: syft-1.0.0
Creator: Organization: Example Corp
Created: 2024-01-15T09:00:00Z

# CycloneDX 표현
"metadata": {
  "tools": [{ "vendor": "anchore", "name": "syft", "version": "1.0.0" }],
  "authors": [{ "name": "Example Corp", "email": "security@example.com" }]
}
```

---

### 7) Timestamp — 타임스탬프

SBOM이 생성된 날짜와 시간. 시간대(timezone) 포함 필수.

| 항목 | 설명 |
|------|------|
| 목적 | SBOM의 최신성 판단. 취약점 발견 전/후 생성 여부 구분 |
| 형식 | ISO 8601 (UTC 권장) |
| 예시 | `2024-01-15T09:00:00Z` |
| 주의 | 로컬 타임존만 기재하면 혼동 발생 — UTC 또는 오프셋 명시 필요 |

```
# SPDX 표현
Created: 2024-01-15T09:00:00Z

# CycloneDX 표현
"metadata": { "timestamp": "2024-01-15T09:00:00Z" }
```

---

## 2. 자동화 지원 — 기계 판독 가능 포맷

NTIA는 SBOM이 사람이 읽는 문서가 아닌, **도구가 자동으로 처리할 수 있는 형식**이어야 한다고 규정한다.

### 인정되는 포맷

| 표준 | 포맷 | NTIA 인정 |
|------|------|-----------|
| SPDX | JSON, YAML, XML, RDF, Tag-Value | ✅ |
| CycloneDX | JSON, XML | ✅ |
| SWID Tags | XML | ✅ |
| CSV, PDF, Excel | — | ❌ (기계 처리 불가) |

### 자동화 지원의 의미

- **생성 자동화**: CI/CD 파이프라인에서 자동으로 SBOM 생성
- **소비 자동화**: 취약점 스캐너, 컴플라이언스 도구가 SBOM을 자동으로 파싱·분석
- **교환 자동화**: 시스템 간 SBOM 데이터를 자동으로 전달·통합

---

## 3. 관행 및 프로세스

데이터 필드와 포맷 외에, SBOM이 실제로 작동하는 방식에 관한 운영 요건이다.

### SBOM 제공 방식

| 방식 | 설명 |
|------|------|
| 소프트웨어와 동봉 | 배포 패키지에 SBOM 파일 포함 |
| 웹 공개 | 공급자 웹사이트에서 직접 다운로드 가능 |
| 요청 시 제공 | 구매자·사용자의 요청에 따라 제공 (최소 요건) |
| API 제공 | SBOM 조회 API 엔드포인트 운영 |

> 요청 시 제공은 최소 요건이지만, 적시성(timeliness)이 보장되어야 한다. 요청 후 수 주가 걸리면 사실상 무의미하다.

### SBOM 갱신 정책

NTIA는 SBOM이 언제 갱신되어야 하는지 명시적 갱신 주기를 강제하지 않지만 다음을 권고한다.

- 소프트웨어 릴리스마다 새 SBOM 생성
- 의존성이 변경될 때마다 SBOM 갱신
- 과거 버전의 SBOM도 보관 (버전 이력 추적)

### 알 수 없는 컴포넌트 처리

모든 컴포넌트를 완전히 파악하지 못한 경우, 이를 명시하는 것이 허용된다.

```json
// CycloneDX — compositions로 완전성 표현
"compositions": [
  {
    "aggregate": "incomplete",
    "assemblies": ["pkg:maven/com.example/my-app@1.0.0"]
  }
]
```

---

## 7개 필드 요약표

| # | 필드명 | 핵심 목적 | CVE 매칭 필요 |
|---|--------|-----------|---------------|
| 1 | Supplier Name | 출처·책임 추적 | 보조 |
| 2 | Component Name | 기본 식별 | 필수 |
| 3 | Version | 취약점 매칭 | **핵심** |
| 4 | Other Unique Identifiers (PURL/CPE) | 자동화 식별·CVE 연동 | **핵심** |
| 5 | Dependency Relationship | 영향 범위 분석 | 필수 |
| 6 | Author of SBOM Data | 신뢰성·책임 | 보조 |
| 7 | Timestamp | SBOM 최신성 판단 | 보조 |

---

## 주요 도구별 최소 요소 충족 현황

| 필드 | Syft | Trivy | cdxgen | SBOM Tool (MS) |
|------|------|-------|--------|----------------|
| Supplier Name | 부분 | 부분 | ✅ | ✅ |
| Component Name | ✅ | ✅ | ✅ | ✅ |
| Version | ✅ | ✅ | ✅ | ✅ |
| PURL | ✅ | ✅ | ✅ | ✅ |
| CPE | ✅ | ✅ | 부분 | ✅ |
| Dependency Relationship | ✅ | 부분 | ✅ | ✅ |
| Author / Tool | ✅ | ✅ | ✅ | ✅ |
| Timestamp | ✅ | ✅ | ✅ | ✅ |

> 공급자명(Supplier Name)은 패키지 메타데이터에 명시되지 않은 경우가 많아 도구마다 채움 정도가 다르다.

---

## 관련 문서

- [미국: EO 14028 & NTIA](02-us-eo14028.md)
- [SBOM 구성요소](../concepts/02-components.md)
- [SPDX 표준](../standards/02-spdx.md)
- [CycloneDX 표준](../standards/03-cyclonedx.md)
