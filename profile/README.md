<p align="center">
  <img src="https://raw.githubusercontent.com/ON-Dongne/artifact/master/assets/logo-horizontal.png" alt="ON동네 로고" width="320" />
</p>

<h1 align="center">ON동네 (ON-Dongne)</h1>

<p align="center">
  <b>실종경보 실시간 수집 + 얼굴 비재현 3D 인상착의 + 비식별 발길 밀집도 기반 시민 참여 수색 플랫폼</b><br />
  운영 서비스: <a href="https://ondongne.site"><b>https://ondongne.site</b></a>
</p>

<p align="center">
  <a href="https://github.com/ON-Dongne/artifact/actions/workflows/ci.yml"><img src="https://github.com/ON-Dongne/artifact/actions/workflows/ci.yml/badge.svg" alt="Artifact Lock & Spec CI" /></a>
  <a href="https://github.com/ON-Dongne/backend/actions/workflows/ci.yml"><img src="https://github.com/ON-Dongne/backend/actions/workflows/ci.yml/badge.svg" alt="Backend CI" /></a>
  <a href="https://github.com/ON-Dongne/frontend/actions/workflows/ci.yml"><img src="https://github.com/ON-Dongne/frontend/actions/workflows/ci.yml/badge.svg" alt="Frontend CI" /></a>
</p>

---

## 서비스 소개

실종경보 재난문자가 발령되어도 시민은 **"어디가 아직 수색되지 않았는지"** 와 **"텍스트 인상착의가 실제로 어떤 모습인지"** 직관적으로 알기 어렵습니다. **ON동네**는 다음 네 가지 엔지니어링 원칙(프로젝트 헌법 `v1.2.0`)을 중심으로 설계되었습니다.

1. **실제 공공 API 이중 수집 및 검증 (`003`)**: 행정안전부 긴급재난문자와 경찰청 안전Dream 실종경보를 주기 수집하고, 정상 0건 / 인증 실패 / 좌표 정밀도(`EXACT`, `REGION`, `NONE`)를 분리 기록합니다.
2. **얼굴 비재현 참고용 3D 인상착의 (`001`)**: LLM 구조화 추출로 상의, 하의, 신발, 체형 정보를 뽑아 Three.js 마네킹으로 시각화하되, 얼굴은 절대 재현하지 않고 근거 없는 부위는 미상(회색)으로 표시합니다.
3. **역추적 방지 비식별 발길 밀집도 (`002`, `004`)**: 수색 동의 중에만 위치를 수집하고, **셀 이탈 후 5분 지연 성숙 + 진행 중 세션 최근 3개 고유 셀 제외** 보호 장치를 거친 Geohash-8 구간별 서로 다른 참여자 수(4단계)만 공개 지도에 표시합니다.
4. **공식 해제와 다중 도메인 완전 파기 (`005`)**: 경보가 해제되면 시민 조회와 신규 쓰기를 즉시 차단(`404` / `409` / WebSocket `ALERT_RELEASED`)하고, 경보 원문과 사진, 수색 동선, 밀집도 집계, 목격 제보 4개 도메인 원자료를 독립 트랜잭션과 재시도 및 확인 파기로 영구 삭제합니다.

---

## 저장소 구성 (Spec-Driven Development)

ON동네는 **Spec-Kit 기반 명세 주도 개발(SDD)** 절차를 따라 명세(`artifact`), 서버(`backend`), 화면(`frontend`) 3개 저장소로 구성됩니다.

| 저장소 | 역할 및 핵심 기술 스택 | 주요 문서 및 경로 |
| :--- | :--- | :--- |
| [**artifact**](https://github.com/ON-Dongne/artifact) | 프로젝트 헌법(`v1.2.0`), 기능 명세(`001`~`005`), API/실시간 계약, 무결성 잠금(`check_lock.py`) | [`constitution.md`](https://github.com/ON-Dongne/artifact/blob/master/.specify/memory/constitution.md), [`SDD.md`](https://github.com/ON-Dongne/artifact/blob/master/SDD.md), [`specs/`](https://github.com/ON-Dongne/artifact/tree/master/specs) |
| [**backend**](https://github.com/ON-Dongne/backend) | Java 17, Spring Boot 4.2, PostgreSQL 16, Flyway, WebSocket, Testcontainers 통합 테스트(193건) | [`README.md`](https://github.com/ON-Dongne/backend/blob/master/README.md), [`deploy/`](https://github.com/ON-Dongne/backend/tree/master/deploy) |
| [**frontend**](https://github.com/ON-Dongne/frontend) | Vue 3, Vite 8, Pinia, PWA, Three.js, Kakao Maps SDK, 3단계 린트(`oxlint` + `eslint` + `lint:design`) | [`README.md`](https://github.com/ON-Dongne/frontend/blob/master/README.md), [`src/`](https://github.com/ON-Dongne/frontend/tree/master/src) |

---

## 시스템 및 CI/CD 아키텍처

```mermaid
flowchart LR
  subgraph PublicAPIs["공공 데이터 및 외부 연동"]
    MOIS["행안부 긴급재난문자 API"]
    SAFE182["경찰청 안전Dream API"]
    KAKAO["Kakao OAuth / Maps / Local"]
    LLM["LLM 인상착의 구조화 추출"]
  end

  subgraph Prod["AWS EC2 운영 환경 (ondongne.site)"]
    NGINX["Nginx 1.27 (TLS / 정적 PWA / WS 프록시)"]
    BOOT["Spring Boot 4.2 (REST + WebSocket)"]
    PG[("PostgreSQL 16 + Flyway")]
    NGINX --> BOOT --> PG
  end

  subgraph DevOps["협업 미러링 및 GitHub Actions CI/CD"]
    GL["SSAFY GitLab (03_team)"]
    HUB["ondongne-hub (실시간 Git / PR / 코멘트 동기화)"]
    GH["GitHub (ON-Dongne) + Actions CI/CD"]
    MM["Mattermost 알림 카드"]
    GL --> HUB
    HUB --> GH
    HUB --> MM
    GH -. "자동 테스트 / 빌드 검증 및 배포" .-> Prod
  end

  PublicAPIs --> BOOT
```

---

## 팀원 및 기능 분담

각 팀원이 기능 단위로 명세(`Specify -> Clarify -> Plan -> Tasks -> Analyze`), 백엔드, 프론트엔드, 자동 테스트를 끝까지 책임지고 상대가 별도 기기에서 재현 검증한 뒤 병합했습니다.

| 팀원 | GitHub | 담당 기능 슬라이스 |
| :--- | :--- | :--- |
| **장민주** | [`@6luv`](https://github.com/6luv) | `001` 경보 발령과 조회 및 3D 착의 추출, `003` 공공 실종경보 이중 수집과 관제 화면, `005` 공식 해제와 다중 도메인 원자료 파기, AWS EC2 운영 인프라 |
| **추창우** | [`@CHOOSLA`](https://github.com/CHOOSLA) | `002` 카카오 인증과 수색 세션 및 위치 묶음 수집, `004` 역추적 방지 발길 밀집도와 실시간 WebSocket 채널 및 목격 제보/112 안내, 디자인 토큰 린트, GitLab-GitHub 실시간 동기화 및 CI/CD |
