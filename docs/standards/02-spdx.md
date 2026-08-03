# SPDX (Software Package Data Exchange)

## 개요

SPDX는 Linux Foundation이 관리하는 오픈 표준으로, 소프트웨어 패키지의 컴포넌트, 라이선스, 저작권, 보안 참조 정보를 교환하기 위한 형식이다. 2010년에 처음 제정되었으며 ISO/IEC 5962:2021로 국제 표준화되었다.

- 공식 사이트: https://spdx.dev
- 최신 버전: SPDX 2.3 (SPDX 3.0 개발 중)
- ISO 표준: ISO/IEC 5962:2021

## 지원 포맷

| 포맷 | 확장자 | 특징 |
|------|--------|------|
| Tag-Value | `.spdx` | 사람이 읽기 쉬운 텍스트 |
| JSON | `.spdx.json` | API·도구 연동에 적합 |
| YAML | `.spdx.yaml` | 가독성 높은 구조화 |
| XML | `.spdx.xml` | 엔터프라이즈 시스템 호환 |
| RDF/XML | `.spdx.rdf` | 시맨틱 웹 활용 |

## 문서 구조

SPDX 문서는 다음 섹션으로 구성된다.

```
Document Creation Information   문서 메타데이터 (버전, 생성자, 타임스탬프)
Package Information             패키지 정보 (이름, 버전, 공급자, 해시 등)
File Information                개별 파일 정보 (선택)
Snippet Information             코드 조각 정보 (선택)
License Information             커스텀 라이선스 정의 (선택)
Relationships                   컴포넌트 간 관계
Annotations                     주석
```

## 예시 (Tag-Value 포맷)

```
SPDXVersion: SPDX-2.3
DataLicense: CC0-1.0
SPDXID: SPDXRef-DOCUMENT
DocumentName: my-app-sbom
DocumentNamespace: https://example.com/sbom/my-app-1.0

PackageName: log4j-core
SPDXID: SPDXRef-log4j-core
PackageVersion: 2.17.1
PackageSupplier: Organization: Apache Software Foundation
PackageDownloadLocation: https://repo1.maven.org/maven2/org/apache/logging/log4j/log4j-core/2.17.1/
FilesAnalyzed: false
PackageChecksum: SHA-256: 9a3e9a609e4e6d4f5c6b7e8d3a2b1c0f...
PackageLicenseConcluded: Apache-2.0
PackageLicenseDeclared: Apache-2.0
PackageCopyrightText: Copyright 2022 Apache Software Foundation
ExternalRef: SECURITY cpe23Type cpe:2.3:a:apache:log4j:2.17.1:*:*:*:*:*:*:*
ExternalRef: PACKAGE-MANAGER purl pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1

Relationship: SPDXRef-DOCUMENT DESCRIBES SPDXRef-log4j-core
```

## SPDX 라이선스 식별자

SPDX는 오픈소스 라이선스를 표준화된 단축 식별자로 표현한다. 이를 통해 라이선스 정보를 기계가 처리할 수 있다.

```
MIT
Apache-2.0
GPL-2.0-only
GPL-2.0-or-later
LGPL-2.1-only
BSD-2-Clause
BSD-3-Clause
MPL-2.0
AGPL-3.0-only
```

복합 라이선스 표현:
```
(MIT OR Apache-2.0)
(GPL-2.0-only AND Classpath-exception-2.0)
LicenseRef-custom-proprietary
```

전체 목록: https://spdx.org/licenses/

## SPDX 3.0 변경사항 (예정)

SPDX 3.0은 현재 개발 중이며 주요 변경 사항은 다음과 같다.

- 모듈화된 프로파일 구조 (Core, Software, Security, Licensing, AI, Dataset 등)
- AI/ML 모델, 데이터셋에 대한 SBOM 지원
- VEX 네이티브 지원
- JSON-LD 기반 시맨틱 모델

## 관련 도구

| 도구 | 용도 |
|------|------|
| Syft | SBOM 생성 (SPDX 출력 지원) |
| Trivy | SBOM 생성 및 취약점 스캔 |
| spdx-tools | SPDX 공식 검증 도구 |
| FOSSology | 라이선스 분석 |

## 관련 문서

- [표준 개요 및 비교](01-overview.md)
- [CycloneDX](03-cyclonedx.md)
