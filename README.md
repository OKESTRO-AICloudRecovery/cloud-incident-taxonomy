# OKESTRO SR Cloud Incident Taxonomy

**오케스트로 SR(기술지원 요청)로 인입된 고객사 클라우드 장애 사례를 분석해 원인 기준으로 분류한 공개 데이터셋**입니다.

![Incidents](https://img.shields.io/badge/incidents-231-blue.svg)
![Records](https://img.shields.io/badge/records-277-blue.svg)
![Taxonomy](https://img.shields.io/badge/taxonomy-14%20%2F%2073%20%2F%20213-blue.svg)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-green.svg)

## 소개

이 데이터는 오케스트로가 운영하는 SR 창구로 실제 고객사가 접수한 장애 사례를 분석한 것입니다.
2025년 2월부터 2026년 7월까지 접수된 기술지원 티켓 중 유형이 '장애'인 **231건**을 대상으로, 처리 과정의 기록을 바탕으로 근본 원인을 정리하고
**3단 계층(domain → subcategory → leaf)** 으로 분류했습니다. 분류 체계는 TSGuard(FSE 2026)의 장애 분류 방식을 따랐습니다.

장애가 난 환경은 공공기관·금융·제조·교육 분야 고객사의 프라이빗 클라우드로, OpenStack 기반 IaaS·CMP, Kubernetes(K8s) 플랫폼,
CI/CD 거버넌스 도구와 그 아래의 Ceph·RabbitMQ·MySQL·스토리지·네트워크·물리 서버까지 포함합니다.
공개 벤치마크의 장애 주입 데이터와 달리 **운영 현장에서 실제로 일어난 장애**의 원인 분포를 보여 준다는 점이 특징입니다.

- 클라우드 장애 원인 분포 연구, 장애 분류기·근본원인 분석 모델의 레이블 체계 설계
- 장애 대응 AI 어시스턴트의 사례 지식(RAG) 구축, 재발 장애 탐지 평가 기준
- 운영 조직의 예방 점검 항목 도출

## 규모

| 항목 | 값 |
|---|---|
| 장애 사건(incident) | 231건 |
| 레코드(record) | 277건 — 원인이 여럿인 사건은 원인마다 1레코드 (다중 원인 사건 35건) |
| 고객사 | 42곳 (익명 코드 C01~C42) |
| 분류 | domain 14 / subcategory 73 / leaf 213 |
| 접수 기간 | 2025-02-11 ~ 2026-07-22 |

### 도메인별 분포

| domain | 레코드 | 사건 | subcategory | leaf |
|---|---:|---:|---:|---:|
| Compute & Virtualization | 34 | 33 | 9 | 27 |
| CI/CD & DevOps Toolchain | 34 | 33 | 8 | 26 |
| Cloud Portal / CMP Application | 30 | 29 | 5 | 21 |
| Storage & Volume | 30 | 29 | 7 | 27 |
| Kubernetes & Container Platform | 23 | 22 | 8 | 19 |
| Network | 23 | 23 | 6 | 20 |
| Database & Messaging Middleware | 23 | 20 | 7 | 17 |
| Hardware & Facility | 18 | 18 | 5 | 11 |
| OS & Host System | 17 | 17 | 5 | 12 |
| Security & Certificates | 15 | 15 | 4 | 14 |
| Other / Undetermined | 11 | 11 | 1 | 1 |
| Operations & Change Management | 11 | 11 | 4 | 10 |
| Backup & DR | 4 | 4 | 2 | 4 |
| Monitoring & Observability | 4 | 4 | 2 | 4 |

![장애 원인 분류 썬버스트](figures/sunburst.svg)

안쪽부터 domain, subcategory, leaf이며 조각의 크기는 **레코드 수**입니다. 원인이 둘인 사건은 두 조각에 각각 들어가므로, 사건 수로 세면 같은 사건이 두 번 세어져 링별 합이 맞지 않습니다.
SVG를 브라우저로 열고 조각에 마우스를 올리면 하위 항목, 해당 사건 목록, 분류 설명을 볼 수 있습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `data/incidents.csv` | 레코드 단위 277행. 사건과 가장 작은 분류(leaf)의 대응표 |
| `data/taxonomy.csv` | 분류 체계 213행. domain · subcategory · leaf와 레코드·사건 수, 분류 설명 |
| `figures/sunburst.svg` | 분류 썬버스트 벡터 그림 (문서·슬라이드 삽입용) |
| `INQUIRY_FORM.md` | 상세 데이터 이용 문의 양식 |

### `data/incidents.csv`

| 컬럼 | 설명 |
|---|---|
| `incident_id` | 사건 번호 `INC-001` ~ `INC-231` (접수일 순) |
| `record` | 사건 안의 원인 순번 (1부터) |
| `n_records` | 그 사건의 원인(레코드) 수 |
| `customer` | 고객사 익명 코드 `C01` ~ `C42` (고객사별 첫 접수 순). 고객사 표기가 없는 SR은 `-` |
| `domain` | 1단 분류 (14종) |
| `subcategory` | 2단 분류 (73종) |
| `leaf` | 3단 분류: 원인 유형 (213종) |
| `raw_leaf_label` | 병합 전 원래 원인 라벨 — 사건 고유의 구체적 원인 서술 |
| `title` | 접수 제목 (비식별 처리) |
| `status` | 처리 상태: `1차지원 처리완료`, `2차지원 처리완료`, `1차지원 처리중`, `1차지원 담당자 할당`, `유지보수 등록`, `보류` |
| `created` | 접수일 (YYYY-MM-DD) |
| `resolved` | 해결일. 해결 일자가 기록되지 않은 사건은 공란 |

### `data/taxonomy.csv`

| 컬럼 | 설명 |
|---|---|
| `domain`, `subcategory`, `leaf` | 분류 경로 |
| `records`, `incidents` | 해당 leaf의 레코드 수, 사건 수 |
| `description` | 원인 유형 설명. 비슷한 원인을 하나로 합친 leaf는 `(병합)` 뒤에 합친 유형을 덧붙임 |

### 사용 예

```python
import pandas as pd

inc = pd.read_csv("data/incidents.csv")
tax = pd.read_csv("data/taxonomy.csv")

# 도메인별 사건 수 (다중 원인 사건은 도메인마다 한 번)
print(inc.drop_duplicates(["incident_id", "domain"]).groupby("domain").size().sort_values(ascending=False))

# 같은 원인 유형이 여러 고객사에서 반복된 leaf
rep = inc.groupby("leaf")["customer"].nunique().sort_values(ascending=False)
print(rep[rep > 1].head(10))
```

## 비식별 처리

공개본은 고객사와 개인을 알아볼 수 있는 정보를 모두 가렸습니다.

| 대상 | 처리 |
|---|---|
| 고객사명 | 익명 코드 `C01`~`C42`로 대체. 제목 본문에 다시 나오는 고객사명은 `[고객사]` |
| 고객 업무 시스템·서비스명 | `[고객 업무 시스템]`, `[고객 AI 플랫폼]` |
| 거점·지역·데이터센터명 | `[거점]`, `[지역]`, `[주센터]`, `[DR센터]`, `[고객 데이터센터]` |
| 서버 호스트명·계정명·내부 코드 | `[호스트]`, `[계정]`, `[내부 코드]` |
| 고객사 협력사명 | `[협력사]` |
| 원본 티켓 번호 | 사건 번호 `INC-xxx`로 대체 (본문 속 다른 티켓 참조도 같은 번호로 변환) |
| 오케스트로 제품명 | 일반 명칭으로 대체: IaaS·CMP 제품 → `OpenStack`, Kubernetes 플랫폼 제품 → `K8s`, CI/CD 거버넌스 제품 → `CI/CD` (제품 버전 번호는 삭제) |
| 담당자·요청자 등 개인 정보 | 포함하지 않음 |

그 밖의 오픈소스·상용 소프트웨어 이름과 버전(Nova, Ceph, RabbitMQ, Jenkins, GitLab 등)은 원인 분석에 필요해 그대로 두었습니다.

## 상세 데이터 문의

원문 티켓 내용, 처리 과정 기록, 조치 근거 자료 등 **더 상세한 데이터가 필요하면** [문의 양식](INQUIRY_FORM.md)에 맞춰
오케스트로 **윤호영 이사**(hy.yun@okestro.com)에게 이메일로 문의해 주세요. 상세 데이터는 고객사 보호를 위해 이용 목적과 범위를 확인한 뒤 협의를 거쳐 제공합니다.

## 인용

```bibtex
@misc{okestro_sr_incident_taxonomy_2026,
  title        = {OKESTRO SR Cloud Incident Taxonomy: Root-cause taxonomy of real-world private cloud incidents},
  author       = {{OKESTRO Co., Ltd.}},
  year         = {2026},
  howpublished = {\url{https://github.com/OKESTRO-AICloudRecovery/cloud-incident-taxonomy}}
}
```

## 라이선스

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). 이용 시 출처(오케스트로 주식회사)를 밝혀 주세요.
비식별 처리된 데이터를 다른 정보와 결합해 고객사나 개인을 다시 식별하려는 시도는 허용하지 않습니다.

## 사사

이 데이터셋은 2025년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행된 연구의 결과물입니다.
(RS-2025-25441560, 클라우드 장애극복을 위한 AI 어시스턴트 기반 운영·관리 자동화 기술개발)

---

**English.** A root-cause taxonomy of 231 real-world private cloud incidents reported by OKESTRO customers through its service request (SR) channel between Feb 2025 and Jul 2026, classified into 14 domains, 73 subcategories and 213 leaf causes (277 cause records; 35 incidents have multiple causes). Customer names, internal systems, sites, hostnames and ticket keys are anonymized. For more detailed data, contact Ho-Young Yun (hy.yun@okestro.com) using the inquiry form.
