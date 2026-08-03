# SBOM 표준 개요

SBOM을 표현하는 방식은 표준화되어 있다. 현재 산업에서 주로 쓰이는 세 가지 표준을 비교한다.

## 주요 표준 비교

| 항목 | SPDX | CycloneDX | SWID Tags |
|------|------|-----------|-----------|
| 관리 주체 | Linux Foundation | OWASP | ISO/IEC 19770-2 |
| 최신 버전 | 2.3 (3.0 진행 중) | 1.6 | 2015 |
| 주요 포맷 | RDF, TV, JSON, YAML, XML | JSON, XML, Protobuf | XML |
| 주 용도 | 라이선스 컴플라이언스 | 보안·취약점 분석 | 소프트웨어 자산 관리 |
| 취약점 표현 | 제한적 | 네이티브 지원 (VEX 포함) | 없음 |
| 서비스 표현 | 미지원 | 지원 | 미지원 |
| 하드웨어 표현 | 미지원 | 지원 | 미지원 |
| 도구 생태계 | 성숙 | 빠르게 성장 중 | 제한적 |

## 언제 무엇을 쓸까

**SPDX**
- 오픈소스 라이선스 컴플라이언스가 주 목적일 때
- Linux Foundation 생태계, 리눅스 커널 관련 프로젝트
- NIST, CISA 등 미국 정부 권고 포맷

**CycloneDX**
- 보안 중심, CVE·취약점 분석이 주 목적일 때
- 컨테이너, 마이크로서비스, DevSecOps 파이프라인
- VEX(Vulnerability Exploitability eXchange) 활용 시
- 서비스·하드웨어·펌웨어까지 표현해야 할 때

**SWID Tags**
- 기업 IT 자산 관리(SAM) 시스템과 연동 시
- ISO 기반 컴플라이언스 환경

> 실무에서는 **CycloneDX**가 보안 도구와의 호환성이 높아 선택되는 경우가 많고, 미국 정부 납품이나 오픈소스 프로젝트에서는 **SPDX**가 요구되는 경우가 있다. 두 포맷 간 변환 도구가 존재하므로 상호 운용은 가능하다.

## 포맷 호환성

주요 SBOM 도구의 출력 포맷 지원 현황:

| 도구 | SPDX | CycloneDX |
|------|------|-----------|
| Syft | ✅ | ✅ |
| Trivy | ✅ | ✅ |
| cdxgen | ❌ | ✅ |
| grype (소비) | ✅ | ✅ |
| SBOM Tool (MS) | ✅ | ✅ |

## 관련 문서

- [SPDX 상세](02-spdx.md)
- [CycloneDX 상세](03-cyclonedx.md)
- [SBOM 구성요소](../concepts/02-components.md)
