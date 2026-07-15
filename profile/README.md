<div align="center">

<h1>정용태</h1>
<h3>Technical Lead · Backend Platform Architect</h3>
<p><strong>From Legacy to Scalable Platforms</strong></p>
<p><strong>Building systems. Modernizing legacy. Leading by code.</strong><br>Architecting for Business Continuity</p>
<p>
  <img alt="Experience" src="https://img.shields.io/badge/Experience-17%2B%20Years-0F766E?style=for-the-badge">
  <img alt="Platform Architecture" src="https://img.shields.io/badge/Platform-Architecture-17324D?style=for-the-badge">
  <img alt="Legacy Modernization" src="https://img.shields.io/badge/Legacy-Modernization-2563EB?style=for-the-badge">
  <img alt="AI and AICC" src="https://img.shields.io/badge/AI-AICC-0F766E?style=for-the-badge">
  <img alt="VMS and DMS" src="https://img.shields.io/badge/VMS-DMS-D97706?style=for-the-badge">
</p>
<p><strong>코드로 만들고, 구조로 이끕니다.</strong></p>

</div>

---

<p align="center">
  <a href="#measured-outcomes">Outcomes</a> ·
  <a href="#who-i-am">Profile</a> ·
  <a href="#architecture-thinking">Architecture</a> ·
  <a href="#representative-projects">Projects</a> ·
  <a href="#legacy-modernization">Modernization</a> ·
  <a href="#engineering-culture-flow">Leadership</a> ·
  <a href="#technology-landscape">Technology</a> ·
  <a href="#cto-lens">CTO Lens</a>
</p>

## Measured Outcomes

| **40%** | **66%** | **9,000 → 390** | **5억 → 0.3억** |
|:---:|:---:|:---:|:---:|
| SK 렌터카 AICC<br>채팅 상담 문의 감소 | PS&M AICC<br>업무 처리량 향상 | PS&M<br>일 반복 처리 대상 축소 | NHN 인증 플랫폼<br>월 운영비 절감 |

> 성과 수치는 이력서에 기재된 프로젝트 측정 결과와 당시 운영 기준을 바탕으로 정리했습니다.

## Who I Am

### 기능을 만드는 개발자를 넘어, 구조를 만드는 Technical Lead

복잡한 시스템을 분석하고 현대화하며, 팀이 계속 개발·운영할 수 있는 플랫폼을 만듭니다.

17년 이상 Java/Spring 백엔드를 기반으로 API 플랫폼, 인증·권한, 데이터 마이그레이션, 클라우드와 CI/CD, AI/AICC, VMS/DMS까지 설계·구현·배포·운영을 하나의 흐름으로 연결해왔습니다. 아키텍처를 문서에서 끝내지 않고 핵심 코드를 직접 작성해 운영 가능한 시스템으로 완성합니다.

```mermaid
flowchart LR
    P["01 · Problem<br/>모호한 요구 · 운영 제약"] --> A["02 · Analyze<br/>호출 · 데이터 · 위험 복원"]
    A --> S["03 · Structure<br/>경계 · 계약 · 우선순위"]
    S --> I["04 · Implement<br/>핵심 코드 · 테스트"]
    I --> D["05 · Deliver<br/>CI/CD · 배포 · 롤백"]
    D --> O["06 · Operate<br/>관측 · 장애 · 피드백"]
```

| Structure | Modernize |
|---|---|
| 복잡한 요구를 경계·계약·책임으로 정리합니다. | 서비스를 멈추지 않고 점진적으로 구조를 전환합니다. |
| **Platformize** | **Lead by Code** |
| 반복 기능과 정책을 API·표준·자동화로 공통화합니다. | 가장 어려운 문제를 직접 해결하고 팀의 기준으로 남깁니다. |

> **Feedback Loop** — 운영에서 얻은 지표와 장애 경험을 다시 비즈니스 판단과 경계 설계로 연결합니다.

## Architecture Thinking

비즈니스 요구부터 운영 피드백까지 하나의 흐름으로 설계합니다.

```mermaid
flowchart LR
    B["Business Context<br/>목표와 제약"] --> R["Requirements<br/>요구사항과 우선순위"]
    R --> A["Architecture<br/>경계 · 데이터 · 보안"]
    A --> API["API & Domain<br/>계약과 책임"]
    API --> I["Implementation<br/>핵심 코드와 테스트"]
    I --> C["CI/CD<br/>배포 · 검증 · 롤백"]
    C --> O["Operations<br/>운영 · 복구 · 관측"]
    O --> F["Feedback<br/>지표와 개선"]
    F -.->|Measure · Learn · Improve| B
```

| 관점 | 확인하는 질문 |
|---|---|
| **Business** | 어떤 성과를 지속 가능하게 만들 것인가? |
| **Boundary** | 경계·데이터·보안·장애 확산을 어떻게 통제할 것인가? |
| **Delivery** | 검증·배포·롤백·관측이 설계에 포함되어 있는가? |
| **Feedback** | 운영 지표가 다음 의사결정으로 다시 연결되는가? |

> **Principle** — 좋은 시스템은 코드 한 조각이 아니라, 비즈니스 목표와 운영 피드백이 끊기지 않는 흐름으로 설계됩니다.

## Technical DNA

도메인이 달라도 반복해서 만들어온 문제 해결 방식입니다.

```mermaid
flowchart TB
    PB(("PLATFORM<br/>BUILDER"))
    PB --- LM["Legacy Modernization"]
    PB --- AP["API Platform"]
    PB --- AU["Authentication"]
    PB --- DM["Domain Modeling"]
    PB --- CL["Cloud"]
    PB --- DE["Delivery"]
    PB --- OB["Observability"]
    PB --- ST["Standardization"]
```

- **Legacy Analysis** — 문서가 부족한 시스템의 호출·데이터·배포 흐름을 역추적해 위험 구간을 식별합니다.
- **Reverse Engineering** — 코드·로그·DB·네트워크·운영 절차를 연결해 실제 동작 모델을 복원합니다.
- **Operating Pattern** — `Analyze → Structure → Implement → Standardize → Operate`

## Representative Projects

| Project | Focus | Role | Outcome |
|---|---|---|---|
| **NHN**<br>Enterprise Platform Modernization | API Gateway · Identity · Multi-tenancy · Data Migration | Platform Operation · Architecture Improvement | 월 운영비 약 **5억 → 3천만원** |
| **SK Telecom AICC**<br>PersonaAI | Common API Layer · GitLab CI/CD · Automation | Technical Lead · Common API & Delivery | **40%**, **66%**, **9,000 → 390** |
| **LogosAI**<br>AI Platform 0→1 | Identity · Security · Secrets · Delivery | Backend Architecture · Production Foundation | Production-ready 공통 기반 |
| **RealHub**<br>Closed-Network VMS/DMS | Map · DMZ/Proxy · Offline Delivery · Video Security | Web Team Lead · Backend Architecture · Standards | 통제 가능한 연계 경계와 추적 가능한 반출 흐름 |

<details>
<summary><strong>01 · NHN — Enterprise Platform Modernization</strong></summary>

### 인증·API·데이터·비용을 하나의 플랫폼 운영 문제로 재구성

| Problem | Solution | Impact |
|---|---|---|
| 서비스별로 분리된 인증 구조<br>Oracle 중심의 높은 운영비<br>API·운영 정책의 불일치 | 그룹사 API Gateway 구조 개선<br>인증 통합과 멀티테넌시 설계<br>Oracle → CUBRID 단계적 전환 | 월 운영비 약 5억 → 3천만원<br>공통 정책과 API 표준 기반<br>운영 복잡도와 중복 축소 |

`API Gateway → Identity → Multi-tenancy → Data Migration`

> **CTO Lens** — 비용 절감은 단일 튜닝이 아니라 인증 통합, 멀티테넌시, 데이터 전환을 운영 가능한 순서로 연결한 결과였습니다.

</details>

<details>
<summary><strong>02 · SK Telecom AICC Platform — PersonaAI</strong></summary>

### 콜봇·챗봇 연계와 반복 업무를 공통 API와 자동화된 전달 체계로 전환

| Problem | Solution | Impact |
|---|---|---|
| 콜봇·챗봇 연계 구조의 복잡성<br>반복 처리와 수작업 부담<br>일관되지 않은 배포 흐름 | 공통 API Layer 구축<br>GitLab CI/CD 기반 반복 배포<br>업무 자동화와 운영 지표 연결 | SK 렌터카 채팅 상담 문의 40% 감소<br>PS&M 업무 처리량 66% 향상<br>일 반복 처리 대상 9,000건 → 약 390건 |

`Contact Channels → Common API → Delivery → Operations`

> **Evidence** — 9,000 → 390은 일 단위 반복·수작업 처리 대상을 약 390건 수준으로 축소한 결과입니다.

</details>

<details>
<summary><strong>03 · LogosAI — AI Platform 0→1</strong></summary>

### 기능 데모가 아니라 인증·보안·배포·운영이 가능한 플랫폼 기반 구축

| Problem | Solution | Impact |
|---|---|---|
| 공통 인증·권한 부재<br>비밀정보와 환경 설정의 운영 위험<br>반복 가능한 배포 경로 부족 | Java 21 · Spring Boot 3<br>JWT · RBAC · 조직/사용자 권한<br>Secret Manager · Docker · CI/CD | Production-ready 공통 기반<br>명확한 Identity·Security 경계<br>재현 가능한 빌드·배포 흐름 |

`Foundation → Identity → Secrets → Delivery → Production`

> **Value** — 0→1 플랫폼의 완성도는 기능 수가 아니라, 다음 기능이 안전하게 쌓일 수 있는 공통 기반으로 판단했습니다.

</details>

<details>
<summary><strong>04 · RealHub — Closed-Network VMS/DMS</strong></summary>

### 지도·영상·보안·폐쇄망을 하나의 운영 아키텍처로 정렬

| Problem | Solution | Impact |
|---|---|---|
| 외부 지도 의존성과 폐쇄망 제약<br>DMZ·Proxy 보안 경계<br>레거시 영상 반출·이벤트 연계 | 지도 의존성 추상화와 Offline Map/Tile<br>표준 REST API와 Docker 환경<br>DRM·Export·Masking 흐름 설계 | 폐쇄망 배포·갱신 경로 정리<br>통제 가능한 외부 연계 경계<br>추적 가능한 영상 보안 운영 |

#### Non-confidential conceptual flow

```mermaid
flowchart LR
    M["Map Sources<br/>Kakao Map · VWorld · NGII"] --> S["Security Boundary<br/>DMZ · Proxy · 접근 통제"]
    S --> O["Offline Delivery<br/>Map / Tile 반입 · 갱신"]
    O --> V["VMS / DMS<br/>CCTV · Event · Playback"]
    V --> E["Video Security<br/>DRM · Export · Masking"]
```

- **Dependency Abstraction** — 지도 공급자와 화면·도메인의 결합을 줄여 교체와 확장 가능성을 확보합니다.
- **Security Boundary** — 외부 접근과 내부 관제 책임을 분리해 망 제약을 구조에 반영합니다.
- **Traceable Export** — 조회·승인·보호 처리·반출의 상태와 책임을 추적 가능한 흐름으로 만듭니다.

> **Disclosure** — 문서화된 역할과 검토 범위를 바탕으로 단순화한 개념도이며, 실제 운영망의 상세 토폴로지는 포함하지 않습니다.

</details>

## Legacy Modernization

현대화의 목표는 새 기술 도입이 아니라 **변경 비용과 운영 리스크를 낮추는 것**입니다.

```mermaid
flowchart LR
    B["BEFORE<br/>Tight coupling<br/>Direct DB integration<br/>Manual delivery<br/>Opaque operations<br/>High change cost"]
    B --> A["Analyze"]
    A --> S["Separate"]
    S --> T["Standardize"]
    T --> U["Automate"]
    U --> Z["Stabilize"]
    Z --> F["AFTER<br/>Clear boundaries<br/>Standard APIs<br/>Automated delivery<br/>Observable operations<br/>Controlled change"]
```

| Context | Transformation |
|---|---|
| **NHN** | Oracle → CUBRID · 인증 통합 · 멀티테넌시 · 비용 최적화 |
| **TicketMonster** | PHP 모놀리스 → Java/Spring · 표준 REST API |
| **리앤한 (Rianhan)** | 모놀리스·수동 운영 → MSA · ECS · CI/CD · 관측 |
| **LogosAI** | 운영 기반 부재 → Identity · Secrets · Delivery |
| **RealHub** | 분산 레거시 연계 → 표준 API · 폐쇄망 · 영상 보안 |

> **Method** — `Analyze → Separate → Standardize → Automate → Stabilize`  
> 서비스를 멈추지 않도록 전환 단위를 작게 만들고 운영 지표로 결과를 확인합니다.

## Engineering Decision Framework

새로움보다 제약과 트레이드오프를 명확히 합니다.

| Trade-off | Decision Rule |
|---|---|
| **Stability vs. New Tech** | 검증된 기술로 충분하면 안정성과 운영 역량을 우선합니다. |
| **Monolith vs. MSA** | 독립 배포·확장·소유권이 실제로 필요할 때만 MSA를 선택합니다. |
| **Automation vs. Control** | 반복 작업은 자동화하되 영향이 큰 작업에는 승인과 수동 통제를 남깁니다. |
| **Performance vs. Simplicity** | 측정 전 최적화를 피하고, 기본값은 단순성과 유지보수성입니다. |
| **Cloud vs. Closed Network** | 클라우드가 아니라 보안·망·배포 제약을 우선해 운영 모델을 설계합니다. |
| **Speed vs. Safety** | 작은 변경·가시성·롤백 가능성으로 속도와 안전을 함께 높입니다. |

> 가장 좋은 아키텍처는 오늘의 제약을 만족하면서 내일의 선택지를 보존하는 가장 단순한 구조입니다.

## Engineering Culture Flow

개인의 해법을 팀이 반복할 수 있는 실행 체계로 바꿉니다.

```mermaid
flowchart LR
    D["01 · Direction<br/>우선순위 · 기술 로드맵"] --> S["02 · Standards<br/>API · 코드 · 환경 · 배포"]
    S --> R["03 · Review<br/>경계 · 운영 리스크"]
    R --> C["04 · CI/CD<br/>작은 배포 · 검증 · 롤백"]
    C --> O["05 · Observe<br/>로그 · 지표 · 장애 신호"]
    O --> I["06 · Incident<br/>탐지 · 완화 · 복구"]
    I --> L["07 · Learning<br/>회고 · 지식 공유"]
    L --> G["08 · Growth<br/>온보딩 · 멘토링 · 자율성"]
    G --> D
```

- **Engineering Culture** — 문제를 숨기지 않고 재현·공유·학습하는 문화를 만듭니다.
- **Git Strategy** — 브랜치·릴리스·Hotfix·태그 기준을 단순하고 예측 가능하게 운영합니다.
- **Onboarding** — 문서·로컬 실행·샘플 흐름·첫 배포까지 진입 장벽을 낮춥니다.
- **Lead by Code** — 가장 어려운 문제를 직접 해결하고 재사용 가능한 기준으로 남깁니다.

## Engineering Principles

| Principle | Practice |
|---|---|
| **01 · Boundary First** | 책임과 데이터의 경계를 먼저 정해야 변경이 안전해집니다. |
| **02 · Simple over Clever** | 팀이 이해하고 운영할 수 있는 단순한 해법을 선택합니다. |
| **03 · Automate Everything** | 반복 작업과 사람 의존 절차를 자동화해 개발자의 시간을 돌려줍니다. |
| **04 · API First** | 화면보다 계약·버전·오류·보안 경계를 먼저 설계합니다. |
| **05 · Measure before Optimize** | 추측 대신 지표로 병목을 확인하고 필요한 곳만 최적화합니다. |
| **06 · Observability by Default** | 로그·메트릭·추적을 설계 시점부터 포함합니다. |
| **07 · Small Deployments** | 작은 변경·빠른 검증·즉시 롤백으로 배포 리스크를 낮춥니다. |
| **08 · Business before Technology** | 기술 선택은 가치·연속성·운영 현실을 따라야 합니다. |

## Technology Landscape

### Core Stack

![Java](https://img.shields.io/badge/Java-Backend-17324D?style=flat-square&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-Framework-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Platform-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Delivery-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab-CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-Messaging-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Data-DC382D?style=flat-square&logo=redis&logoColor=white)

| Area | Experience |
|---|---|
| **Core Backend** | Java · Spring Framework · Spring Boot · JPA · REST API · Batch |
| **Architecture** | MSA · API Gateway · OpenAPI · JWT · RBAC · Multi-tenancy · Legacy Modernization |
| **Delivery** | Docker · GitLab CI/CD · Jenkins · GitHub Actions · AWS CodePipeline |
| **Cloud & Data** | AWS · NCP · ECS · Oracle · MySQL · PostgreSQL · CUBRID · Redis |
| **Messaging & Ops** | Kafka · RabbitMQ · Grafana · ELK · Whatap · 장애 분석 · 운영 표준 |
| **Domain** | AI Platform · AICC · CCTV · VMS/DMS · Map Platform · DRM · Closed Network/DMZ/Proxy |

> 기술은 목적이 아니라 구조를 구현하고 운영 결과를 만드는 수단입니다.

## Career Evolution

회사 이름보다 해결해온 문제의 확장으로 본 17+년입니다.

```mermaid
flowchart LR
    J["Java<br/>Server Foundations"] --> S["Spring<br/>Enterprise Structure"]
    S --> R["REST<br/>Service Integration"]
    R --> A["API Platform<br/>Gateway · Auth · OpenAPI"]
    A --> C["Cloud<br/>AWS · NCP · Containers"]
    C --> M["MSA<br/>Domain Boundaries"]
    M --> AI["AI & AICC<br/>Platform · Automation"]
    AI --> V["VMS / DMS<br/>Map · Video · Closed Network"]
```

| Stage | Career Context |
|---|---|
| **Foundations** | NHN · TicketMonster — Java · API · Legacy |
| **Service & Scale** | KTIS · Lotte — Operations · Cost |
| **Cloud & MSA** | 리앤한 — ECS · CI/CD · Observability |
| **AI / AICC** | PersonaAI · LogosAI — Platform · Automation |
| **VMS / DMS** | RealHub — Map · Video · Closed Network |

> 도메인은 바뀌었지만, 복잡성을 분석하고 운영 가능한 플랫폼으로 바꾸는 역할은 일관되었습니다.

## CTO Lens

기술 선택보다 비즈니스 연속성, 운영 현실, 팀의 실행 가능성을 먼저 봅니다.

```mermaid
flowchart LR
    T["Technology<br/>기술 후보 · 성숙도"] --> A["Architecture<br/>경계 · 계약 · 복잡성 통제"]
    A --> O["Operation<br/>배포 · 관측 · 장애 대응"]
    O --> B["Business<br/>가치 · 비용 · 연속성"]
    B --> P["People<br/>소유권 · 표준 · 팀 성장"]
```

| Lens | Question |
|---|---|
| **Business Continuity** | 기술 변화 중에도 핵심 서비스와 운영 책임이 지속되는가? |
| **Operational Reality** | 망·보안·배포·장애 제약이 설계에 실제로 반영되어 있는가? |
| **Trade-off** | 성능·속도·유연성의 이득이 복잡성과 변경 비용을 정당화하는가? |
| **Team Ownership** | 경계와 표준이 팀의 소유권과 의사결정을 더 명확하게 만드는가? |
| **Cost & Complexity** | 도입 비용뿐 아니라 운영 인력·학습·장애 비용까지 감당 가능한가? |
| **Feedback** | 운영 지표와 장애 경험이 다음 투자와 아키텍처 판단으로 되돌아오는가? |

## Why Me

```mermaid
flowchart LR
    A["Analyze<br/>레거시 · 제약 · 동작 복원"] --> S["Structure<br/>경계 · 계약 · 우선순위"]
    S --> M["Modernize<br/>점진 전환 · 리스크 통제"]
    M --> D["Deliver<br/>코드 · CI/CD · 운영 연결"]
    D --> O["Operate<br/>관측 · 장애 · 피드백"]
    O --> L["Lead<br/>표준 · 리뷰 · 팀 성장"]
```

| Strength | Value |
|---|---|
| **Platform Builder** | API·인증·데이터·배포·관측을 하나의 운영 모델로 연결합니다. |
| **Legacy Modernizer** | 문서보다 실제 호출·데이터·운영 흐름에서 시스템을 읽고 점진적으로 전환합니다. |
| **Hands-on Lead** | 아키텍처를 문서에서 끝내지 않고 가장 어려운 코드를 직접 해결합니다. |
| **Business Continuity** | 새 기술보다 운영 안정성, 변경 비용, 선택지 보존을 우선합니다. |
| **Measured Delivery** | 40%·66%·9,000→390·운영비 절감처럼 결과로 구조의 가치를 확인합니다. |
| **Team Enablement** | 개인의 해법을 표준·리뷰·자동화·온보딩으로 팀의 실행력에 남깁니다. |

<div align="center">

<h2>I build systems that survive beyond the first release.</h2>
<p><strong>기능 하나보다, 다음 기능과 다음 엔지니어가 안전하게 이어갈 수 있는 구조를 남깁니다.</strong></p>
<hr>
<h3>Good software is not finished when it ships.</h3>
<h3>It is finished when the next engineer can safely build on top of it.</h3>
<p>좋은 소프트웨어는 배포로 끝나지 않습니다.<br>다음 엔지니어가 안전하게 확장할 수 있을 때 비로소 완성됩니다.</p>
<p><strong>정용태</strong><br>Technical Lead · Backend Platform Architect</p>

</div>
