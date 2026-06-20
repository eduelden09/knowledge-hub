# Knowledge Hub PRD v0.2

개인 생산성 중심 지식 허브 + RAG Search (Copilot SDK · Azure 기반)

| 항목 | 내용 |
| --- | --- |
| 문서 버전 | v0.2 Draft |
| 작성일 | 2026-06-20 |
| 제품 범위 | Phase 1 ~ Phase 3 전체 구현 범위 포함 |
| 작성 기준 | 업로드된 손그림 스케치와 구두 요구사항을 PRD 형태로 재구성 |
| 핵심 요청 | 개인 생산성 강조, 최신 UI/UX, 전 단계 구현, 기능별 수정 용이성 확보 |
| 필수 기술 요건 | (1) 모든 AI 기능은 **GitHub Copilot SDK**로 구현, (2) 전체 서비스는 **Azure 클라우드**에 배포 |
| 제품 성격 | **기업용(Enterprise) 제품이 아님.** 개인 사용자의 생산성을 높이는 개인용 지식·업무 도구 |

문서 목적: 이 문서는 Knowledge Hub의 제품 요구사항을 기능 단위로 분해해 개발, 디자인, 기획, QA가 같은 기준으로 구현할 수 있도록 작성한 PRD 초안입니다. 본 제품은 조직 단위 도입을 전제로 한 기업용 플랫폼이 아니라, 한 사람의 지식과 업무 흐름을 정리·검색·요약해 개인 생산성을 끌어올리는 것을 목표로 합니다.

## 0. 필수 기술 요건 (Must-have)

다음 두 요건은 Phase 1부터 Phase 3까지 모든 단계에서 반드시 충족해야 하는 비협상(non-negotiable) 제약입니다.

| 요건 | 내용 | 적용 범위 |
| --- | --- | --- |
| Copilot SDK 필수 | 검색 답변·요약·태깅·브리핑 등 모든 AI/LLM 기능은 GitHub Copilot SDK(`@github/copilot-sdk`, `CopilotClient`, `createSession`, `sendAndWait`)로 구현한다. 별도 LLM SDK를 1차 구현 수단으로 사용하지 않는다. | Phase 1~3 전체 AI 기능 |
| Azure 배포 필수 | 프런트엔드·백엔드·작업 큐·벡터 저장소 등 전체 서비스는 Azure(예: Azure Container Apps, Azure Storage/Blob, Azure AI Search 또는 pgvector on Azure Database for PostgreSQL)에 배포한다. 배포 자동화는 `azd up` 기반 IaC로 구성한다. | Phase 1~3 전체 인프라 |
| Azure AI Foundry 모델 연동 | Copilot SDK의 모델 백엔드는 **Azure AI Foundry**에 배포된 모델(BYOM)을 사용한다. 배포/구동 시 Foundry 모델 구성을 자동 감지해 AI 기능을 **즉시 활성화**한다. | Phase 1~3 전체 AI 기능 |
| 모델 자동 프로비저닝 | 사용 가능한 Foundry 모델이 없으면 배포 파이프라인이 최신 GPT 계열의 우수한 모델(예: `gpt-4o` 또는 그 이상의 최신 버전)을 Azure AI Foundry에 자동 생성·배포한다. | Phase 1~3 전체 AI 기능 |

- Copilot SDK는 BYOM(Bring Your Own Model) 구성을 허용하되, 호출 인터페이스는 Copilot SDK 세션 API로 일원화하고, 모델 백엔드는 Azure AI Foundry에 배포된 모델을 사용한다.
- 앱 기동 시 Azure AI Foundry의 모델 배포 상태를 점검해 존재하면 즉시 AI 기능을 활성화하고, 없으면 최신 GPT 계열의 우수한 모델을 자동으로 생성·배포한 뒤 활성화한다(11.3절 참조).
- 개인 사용자 환경을 우선하므로 Azure 리소스는 단일 사용자/소규모 사용을 기준으로 비용 효율적으로 구성한다(서버리스·소비 기반 우선).
- 두 요건은 6장 Phase 표와 8장 설계 원칙, 11장 AI/RAG 설계에 일관되게 반영된다.

## 1. 제품 개요

Knowledge Hub는 개인이 다루는 흩어진 지식과 자료를 프로젝트 단위로 수집, 정리, 검색, 요약해 개인 생산성을 높이는 개인용 지식 도구입니다. 조직 전체에 도입하는 기업용 플랫폼이 아니라, 한 사람의 업무·학습·아이디어 흐름을 한곳에서 관리하는 데 초점을 둡니다. 모든 AI 기능은 Copilot SDK로 구현하고 전체 서비스는 Azure에 배포합니다.

| 구분 | 내용 |
| --- | --- |
| 제품 비전 | 내가 모은 모든 지식을 연결하고, 출처가 명확한 AI 검색/요약/추천으로 개인의 일과 학습을 가속하는 생산성 도구 |
| 주요 사용자 | 1인 지식 노동자, 프리랜서, 개발자, 기획/리서치 담당 개인, 학습자 등 개인 사용자 |
| 핵심 가치 | 찾기 어려운 내 지식 → 검색 가능한 지식, 흩어진 자료 → 프로젝트 단위 지식, AI 답변 → 출처 기반 검증 가능 답변 |
| 주요 차별점 | 단순 문서 저장소가 아니라 개인 워크플로우·위키·RAG·자동 태깅이 결합된, Copilot SDK 기반 개인 생산성 허브 |
| 제품 성격 | 기업용이 아님. 개인 단위 사용을 우선하며, 협업/조직 거버넌스는 선택적 확장 요소로만 다룸 |
| 기술 제약 | AI = Copilot SDK 필수, 배포 = Azure 필수 (0장 참조) |
| 구현 전략 | Phase 1~3 전체 범위를 정의하되, Feature Flag와 모듈 구조로 단계별 출시 및 기능별 변경을 용이하게 함 |

## 2. 문제 정의와 목표

| 문제 ID | 문제 |
| --- | --- |
| P1 | 자료가 OneDrive, Notion, GitHub, 웹사이트, 개인 PC, CRM 등에 흩어져 있어 검색 비용이 큼 |
| P2 | 프로젝트별 맥락, 고객 이력, 회의록, 산출물이 연결되지 않아 온보딩과 인수인계가 느림 |
| P3 | AI 검색을 도입해도 출처/권한/최신성/신뢰도 관리가 없으면 업무에 쓰기 어려움 |
| P4 | 태그/카테고리/폴더 체계가 수동 관리되면 시간이 지날수록 깨짐 |
| P5 | 기능을 계속 추가할수록 UI와 백엔드가 강결합되어 수정 비용이 증가할 수 있음 |

### 2.1 제품 목표

- 개인의 프로젝트 기반 Knowledge Base를 생성하고, 모든 지식 자산을 프로젝트/태그/카테고리로 연결한다.
- URL·파일·외부 서비스 커넥터를 통해 지식을 자동 수집하고, 파싱·청킹·임베딩·색인을 자동화한다.
- 검색 결과는 Copilot SDK 기반 AI 요약, 원문 출처, 관련 문서, 태그, 프로젝트 맥락을 함께 제공한다.
- 개인의 할 일·일정·노트와 지식을 연결해 하루 단위의 생산성을 높인다.
- 전체 서비스를 Azure에 배포하고 `azd up` 기반으로 재현 가능하게 구성한다.
- 기능별 모듈화, 설정 기반 UI, 프롬프트 버전 관리, 커넥터 플러그인 구조로 변경이 쉬운 제품을 만든다.

### 2.2 Non-goals

- **기업용(Enterprise) 플랫폼을 목표로 하지 않는다.** 다수 조직·부서 운영, 복잡한 조직 권한 체계, ERP/그룹웨어 대체는 범위에서 제외한다.
- CRM·다인 협업·관리자 거버넌스 기능은 개인 사용을 방해하지 않는 범위에서 선택적 확장(Phase 2~3 opt-in)으로만 다룬다.
- 모든 외부 서비스 커넥터를 동시에 완성하기보다 공통 커넥터 인터페이스를 먼저 만들고 우선순위에 따라 확장한다.
- AI 답변이 원문 검토를 완전히 대체하지 않으며, 항상 출처 확인 흐름을 제공한다.
- AI 구현 수단을 Copilot SDK 외의 별도 LLM SDK로 대체하지 않는다(0장 필수 요건).

## 3. 사용자와 핵심 시나리오

본 제품은 개인 사용자의 생산성을 우선하므로, 페르소나는 조직 역할이 아닌 개인 사용 맥락을 기준으로 정의한다.

| Persona | 주요 니즈 | 핵심 기능 |
| --- | --- | --- |
| 1인 지식 노동자 | 흩어진 내 자료를 모아 현황·결정·할 일을 빠르게 정리 | 개인 대시보드, Wiki, AI 요약, 관련 문서 추천 |
| 프리랜서/1인 사업 | 여러 프로젝트 자료와 메모를 프로젝트 단위로 관리 | 프로젝트 워크스페이스, 타임라인, AI 브리핑 |
| 개발자 | GitHub/문서/메모를 검색하고 근거 코드/문서를 확인 | GitHub 커넥터, 코드/문서 검색, 출처 뷰어 |
| 기획/리서치 담당 개인 | 자료 조사·비교·요약을 한곳에서 수행 | AI Answer, Summary, Research Mode, Source-first UI |
| 학습자 | 학습 자료를 모아 맥락을 빠르게 이해하고 복습 | 온보딩 Summary, 추천 문서, 지식 그래프 |

### 3.1 핵심 사용자 여정

- New Project 생성 → URL/파일/커넥터 연결 → 자동 파싱/태깅/카테고리 → 프로젝트 지식베이스 생성
- 검색어 입력 → AI Summary 확인 → 출처 카드 검토 → 관련 문서/CRM/Wiki로 이동 → 필요한 문서 저장/공유
- 고객사 선택 → 연결된 프로젝트/회의록/제안서/이슈 확인 → AI가 최근 변경사항과 리스크 요약
- 관리자 설정 → 커넥터 권한/동기화 주기/보안 정책 설정 → 감사 로그 확인
- Agent 실행 → 특정 프로젝트의 주간 브리핑 생성 → 누락된 문서/태그 추천 → 승인 후 Wiki 업데이트

## 4. 최신 UI/UX 방향

제품 UI는 데스크톱 업무 환경을 우선으로 하되, 태블릿/모바일에서도 핵심 검색과 요약 확인이 가능해야 합니다.

| 원칙 | 적용 방식 |
| --- | --- |
| Source-first AI | AI 답변보다 출처를 먼저 검증할 수 있게 답변 카드와 Source Panel을 항상 연결 |
| Adaptive Layout | 화면 크기에 따라 좌측 Rail, Bottom Nav, Drawer를 전환하고 검색/요약 핵심 플로우는 유지 |
| Command-first UX | Ctrl/Cmd+K로 검색, 프로젝트 이동, 문서 추가, AI 액션을 빠르게 실행 |
| Progressive Disclosure | 처음에는 Summary/핵심 카드만 보이고, 필요 시 원문·메타데이터·청크·로그를 확장 |
| Human-in-the-loop | AI 태그/카테고리/요약은 추천으로 시작하고 사용자가 승인/수정/되돌리기 가능 |
| Explainable AI | 사용한 문서, 검색 범위, 업데이트 시점, 신뢰도/주의 문구를 명확히 표시 |
| Composable UI | 대시보드 위젯, 검색 필터, 문서 액션, AI 패널을 모듈형 컴포넌트로 구성 |
| Accessibility | 키보드 탐색, 명확한 포커스, 충분한 대비, 스크린리더 라벨, 색상 외 상태 표시 제공 |

### 4.1 권장 화면 레이아웃

```
App Shell
├─ Top Bar: Global Search / Command Palette / Notifications / Profile
├─ Left Nav Rail: Home, Search, Projects, CRM, Wiki, Archive, Admin
├─ Project Sidebar: Project tree, folders, tags, categories, saved views
├─ Main Canvas: Dashboard, Search Results, Document Viewer, Wiki Editor
└─ Right AI Panel: Summary, Ask, Related, Actions, Trace/Citations
```

| 화면 | 주요 내용 | UX 요구사항 |
| --- | --- | --- |
| Home Dashboard | 최근 프로젝트, 최근 문서, 추천 문서, 내 할 일, AI 브리핑 | 위젯 기반. 사용자가 표시/순서/필터를 수정 |
| Search | 통합 검색, AI Summary, 필터, 출처 카드, 관련 문서 | 검색어 입력 후 즉시 Summary + Source + Actions 표시 |
| Project Detail | 프로젝트 개요, 문서, Wiki, 연결 고객, 태그, 활동 이력 | 프로젝트가 지식의 기본 컨텍스트 |
| Connect Center | OneDrive/Notion/GitHub/Web/CRM 연결 및 동기화 상태 | 커넥터별 권한, 주기, 스코프 설정 |
| Document Viewer | 원문 미리보기, 하이라이트, 청크, 메타데이터, 관련 질문 | AI 답변에서 클릭 시 근거 위치로 이동 |
| Admin | 권한, 역할, 보안, 프롬프트, 기능 플래그, 감사 로그 | 기능별 설정과 운영 정책 관리 |

## 5. 정보 구조와 화면 구조

```
Organization
└─ Workspace
   ├─ Project
   │  ├─ Documents / URLs / Images / Videos / Markdown
   │  ├─ Wiki Pages
   │  ├─ Tags / Categories / Folder Tree
   │  ├─ AI Summaries / Q&A Sessions
   │  └─ CRM Links / Customer Timeline
   ├─ Global Search Index
   ├─ Connectors
   ├─ Archive
   └─ Admin / Audit / Analytics
```

| 메뉴 | 목적 | 주요 기능 |
| --- | --- | --- |
| Home | 개인화 대시보드 | 최근/추천/알림/요약 |
| Search | 전체 검색과 AI 답변 | 검색, 필터, 출처, 저장된 검색 |
| Projects | 프로젝트 기반 지식베이스 | Project CRUD, 문서, Wiki, 멤버, 권한 |
| CRM | 고객/거래/프로젝트 연결 | 고객별 히스토리, 관련 문서, 담당자 |
| Wiki | 정리된 지식 페이지 | 프로젝트 Wiki, 전사 Wiki, 템플릿 |
| Archive | 폴더 트리/보관함 | 보관, 만료, 이관, 삭제 정책 |
| Admin | 운영 설정 | 권한, 커넥터, 프롬프트, Feature Flag, 감사 로그 |

## 6. Phase 1~3 구현 범위

모든 Phase는 0장의 필수 기술 요건을 공통으로 적용한다. 즉, 모든 AI 기능은 Copilot SDK로 구현하고, 모든 단계의 서비스는 Azure에 배포한다. 또한 본 제품은 개인 생산성 도구이므로 각 Phase는 개인 사용자 시나리오를 우선한다.

| 단계 | 목표 | 포함 기능 | 공통 필수 요건 | 완료 기준 |
| --- | --- | --- | --- | --- |
| Phase 1 Core | 개인용 MVP 지식 허브 | 프로젝트 생성, 파일/URL 업로드, 파싱/임베딩, 통합 검색, AI Summary, 태그/카테고리, 개인 대시보드 Lite | AI 기능 = Copilot SDK 세션 구현, 서비스 = Azure(`azd up`) 최초 배포 파이프라인 구축 | 개인이 프로젝트를 만들고 문서를 넣은 뒤 Copilot SDK 기반의 출처 있는 AI 검색을 Azure에서 수행할 수 있음 |
| Phase 2 Connect & Workflow | 외부 연결과 개인 워크플로우 | OneDrive/Notion/GitHub/Web 커넥터, Wiki, 개인 타임라인, 고급 필터, 추천 문서, 개인화 대시보드 (CRM·협업은 opt-in) | Copilot SDK 기반 요약/추천, Azure 커넥터 Sync Job·Secret 관리 | 흩어진 내 지식을 자동 동기화하고 프로젝트 단위로 개인 업무에 활용 가능 |
| Phase 3 Agentic Intelligence | 자동화와 개인 지식 운영 | 에이전트 브리핑, 지식 그래프, 자동 업데이트 제안, 개인 워크플로우, 고급 분석, API/Plugin, 품질/중복 관리 | Copilot SDK Agent/세션으로 에이전트 구현, Azure 상 비동기 워크플로우·스케일 구성 | AI(Copilot SDK)가 개인 지식 운영을 보조하고 사용자는 승인/수정 중심으로 관리 |

### 6.1 주요 마일스톤

| Milestone | 명칭 | 주요 산출물 |
| --- | --- | --- |
| M1 | 기초 인프라 (Azure) | Auth, Workspace, Project, Azure Storage/Blob, DB, Vector Store(Azure AI Search 또는 pgvector), `azd` IaC, 기본 UI Shell |
| M2 | 수집/색인 | Upload, URL, Parser, Chunking, Embedding, Indexing Job, Sync Status |
| M3 | 검색/AI (Copilot SDK) | Hybrid Search, Copilot SDK 기반 AI Answer/Summary, Source Card, Feedback, Saved Search |
| M4 | 정리 체계 | Tag, Category, Folder Tree, Wiki, Related Docs |
| M5 | 연계 | Connectors, GitHub/Notion/OneDrive/Web Sync (CRM·고객 타임라인은 opt-in) |
| M6 | 자동화 (Copilot SDK Agent) | Agent, Knowledge Graph, Insight Alert, 개인 Workflow, Prompt Registry |
| M7 | 운영화 | Audit, Analytics, Security Review, Performance, Azure Monitoring, Data Quality |

## 7. 기능별 요구사항

| ID | 기능 | 범위 | Phase | 수정 용이성 포인트 |
| --- | --- | --- | --- | --- |
| F-01 | Global App Shell | Top Bar, Nav Rail, Command Palette, Right AI Panel | P1 | 전체 UX의 공통 레이아웃. 기능 플래그로 메뉴 노출 제어 |
| F-02 | Dashboard | 개인/프로젝트 대시보드, 위젯, AI 브리핑 | P1→P2 | 위젯 추가/순서/필터를 설정 기반으로 변경 |
| F-03 | Project Workspace | Project CRUD, 멤버, 상태, 설명, 폴더 트리 | P1 | 모든 문서와 검색의 기본 컨텍스트 |
| F-04 | Upload & URL Ingestion | 파일/URL 업로드, 파싱, OCR 옵션, Job 상태 | P1 | 새로운 파서 추가가 쉬운 Pipeline Step 구조 |
| F-05 | Connect Center | OneDrive/Notion/GitHub/Web/CRM 커넥터 | P2 | ConnectorAdapter 인터페이스로 플러그인화 |
| F-06 | RAG Indexing | 청킹, 임베딩, 하이브리드 검색, 리랭킹 | P1→P3 | 전략/모델/청크 크기/필터를 설정화 |
| F-07 | Search Experience | 검색창, 필터, AI Summary, Source Card, Saved Search | P1 | 검색 UI와 Search API 분리. 필터 정의를 스키마화 |
| F-08 | AI Answer/Research | 질의응답, 요약, 비교, 리서치 모드, 출처 추적 | P1→P3 | Prompt Registry로 기능별 프롬프트 변경 가능 |
| F-09 | Document Viewer | 원문 미리보기, 하이라이트, 메타데이터, 청크 보기 | P1 | 파일 타입별 Viewer Plugin |
| F-10 | Tag & Category | 자동/수동 태그, 카테고리, 관리 화면 | P1→P2 | 분류 정책과 태그 추천 모델 분리 |
| F-11 | Wiki/Knowledge Base | 프로젝트 Wiki, 템플릿, FAQ, 용어집 | P2 | Markdown/블록 에디터. 문서→Wiki 변환 |
| F-12 | CRM Link | 고객/담당자/거래/프로젝트 연결 | P2 | CRM 객체와 Project/Document 관계 모델화 |
| F-13 | Archive | 보관, 만료, 이관, 삭제, Folder Tree | P1→P2 | Retention Policy 설정 가능 |
| F-14 | Agent & Workflow | 주간 브리핑, 누락 문서 감지, 자동 Wiki 제안 | P3 | 승인 기반 Human-in-the-loop |
| F-15 | Admin & Governance | 권한, Feature Flag, Prompt, Connector, Audit | P1→P3 | 운영자가 기능별 정책 수정 |
| F-16 | Analytics | 검색어, 미조회 문서, 인기 태그, 품질 지표 | P2→P3 | 사용률과 지식 품질 개선에 활용 |

### F-01 Global App Shell

목적: 모든 화면의 공통 골격을 제공하고 기능 추가 시 메뉴/라우트/권한/패널이 자동 반영되도록 한다.

- Top Bar: 전역 검색, Command Palette, 알림, 사용자 메뉴, 워크스페이스 전환
- Left Nav Rail: Home/Search/Projects/CRM/Wiki/Archive/Admin. 메뉴는 Feature Registry에서 관리
- Right AI Panel: 현재 화면 컨텍스트를 인식해 Summary, Ask, Related, Actions 제공
- Keyboard UX: Ctrl/Cmd+K, / 검색, g+p 프로젝트 이동, g+s 검색 이동
- 반응형: 데스크톱 Nav Rail, 태블릿 Drawer, 모바일 Bottom/Sheet 구조

수용 기준

- 메뉴/라우트/권한이 Feature Registry와 동기화된다.
- 새 기능 추가 시 App Shell 코드를 직접 수정하지 않고 config 등록만으로 1차 노출 가능하다.

### F-02 Dashboard

목적: 사용자와 프로젝트 상황을 한눈에 보여주는 진입 화면이다.

- 개인 Dashboard: 최근 본 문서, 내 프로젝트, 즐겨찾기, 최근 검색, 추천 문서
- 프로젝트 Dashboard: 프로젝트 Summary, 최근 변경, 주요 태그, 관련 고객, 리스크, 누락 문서
- AI Briefing: “오늘 봐야 할 변경사항”, “이번 주 고객 이슈” 자동 생성
- Widget 기반 구성: 위젯 추가/삭제/순서/필터 저장

수용 기준

- 위젯 데이터 소스, 표시 조건, 권한을 독립 설정할 수 있다.
- 빈 상태에서는 샘플 액션: 프로젝트 만들기, 문서 업로드, 커넥터 연결을 안내한다.

### F-03 Project Workspace

목적: 프로젝트를 Knowledge Hub의 기본 단위로 관리한다.

- Project 생성: 이름, 설명, 고객, 상태, 담당자, 접근 권한, 기본 카테고리
- Project Base: 문서, URL, Wiki, CRM, 태그, 폴더, 활동 이력 통합
- 템플릿: 고객 프로젝트, 내부 연구, 개발 과제, 제안/영업 프로젝트 템플릿
- 프로젝트별 검색 범위 제한과 공유 링크 지원

수용 기준

- 프로젝트 생성 후 3분 이내에 첫 문서 업로드와 검색이 가능해야 한다.
- 프로젝트별 권한과 전사 권한이 충돌할 경우 더 제한적인 권한을 적용한다.

### F-04 Upload & URL Ingestion

목적: 파일과 URL을 등록해 자동으로 검색 가능한 지식으로 변환한다.

- 지원 파일: PDF, DOCX, PPTX, XLSX, TXT, MD, 이미지, 회의록 텍스트
- URL 등록: 단일 페이지, Sitemap, 특정 도메인 범위, 재수집 주기
- 파이프라인: 수집 → 파싱 → 정규화 → 청킹 → 임베딩 → 색인 → 태그/카테고리 추천
- 상태 표시: 대기, 처리 중, 실패, 완료, 재시도, 제외됨
- 업로드 시 프로젝트/카테고리/태그/공개 범위 지정

수용 기준

- 업로드 실패 시 원인과 재시도 액션을 제공한다.
- 파서와 임베딩 모델은 설정으로 교체 가능해야 한다.

### F-05 Connect Center

목적: 외부 지식 저장소를 연결하고 동기화한다.

- 커넥터: OneDrive, Notion, GitHub, 웹사이트, CRM을 우선순위로 제공
- 동기화 설정: 범위, 주기, 권한 매핑, 삭제/보관 정책, 충돌 처리
- 커넥터 상태: 마지막 동기화, 오류, 변경 수, 권한 만료 알림
- Webhook 또는 주기적 Sync Job 지원

수용 기준

- 모든 커넥터는 동일한 ConnectorAdapter 계약을 따른다.
- 커넥터별 UI는 공통 설정 컴포넌트 + 커넥터별 확장 필드로 구성한다.

### F-06 RAG Indexing

목적: 업로드/동기화된 데이터를 검색과 AI 답변에 적합하게 색인한다.

- 문서 단위와 청크 단위 메타데이터 저장: 프로젝트, 고객, 권한, 태그, 원문 위치
- Hybrid Search: 키워드 + 벡터 + 메타데이터 필터 + 리랭킹
- 권한 필터: 검색 전/중/후 모든 단계에서 사용자 권한을 적용
- Incremental Indexing: 변경된 문서만 재처리
- Index Quality: 중복, 오래된 문서, 실패 문서, 미분류 문서 리포트

수용 기준

- 검색 결과는 사용자에게 허용된 원문만 반환한다.
- 검색 전략과 모델 파라미터는 Admin에서 기능별로 변경 가능하다.

### F-07 Search Experience

목적: 사용자가 필요한 지식을 가장 빠르게 찾는 핵심 화면이다.

- 전역 검색: 모든 프로젝트/고객/문서/Wiki/CRM 통합 검색
- 컨텍스트 검색: 현재 프로젝트 또는 고객 범위로 제한 검색
- 필터: 프로젝트, 고객, 날짜, 작성자, 파일 타입, 태그, 카테고리, 출처, 신뢰도
- 결과 영역: AI Summary, Top Sources, Related Docs, People/CRM, Suggested Questions
- 검색 결과 저장: Saved Search와 알림 조건으로 저장

수용 기준

- 검색 결과 첫 화면에서 답변 요약과 원문 출처가 동시에 보여야 한다.
- 필터 추가/삭제는 Filter Schema 수정으로 가능해야 한다.

### F-08 AI Answer & Research Mode

목적: AI가 질문에 답하고 문서 요약, 비교, 리서치 작업을 지원한다.

- Ask: 선택 범위 또는 전체 프로젝트에 질문
- Summary: 프로젝트/문서/고객 단위 요약
- Compare: 문서 버전 또는 프로젝트 간 차이 비교
- Research Mode: 여러 출처를 조사해 구조화된 답변 생성
- Trace: 사용된 문서, 문장/청크, 검색어, 모델 버전 표시
- Feedback: 맞음/틀림/누락/출처 오류 피드백 수집

수용 기준

- AI 답변에는 최소 1개 이상의 출처 카드가 연결되어야 한다. 단, 출처가 없을 경우 “근거 부족”으로 표시한다.
- 프롬프트와 출력 포맷은 Prompt Registry에서 버전 관리한다.

### F-09 Document Viewer

목적: 원문과 AI 답변 근거를 확인하는 뷰어다.

- 파일 타입별 Viewer: PDF, Office, Markdown, 이미지 OCR, 웹페이지 Snapshot
- 하이라이트: AI 답변 근거 문장 또는 청크를 원문에서 표시
- Metadata Panel: 프로젝트, 고객, 작성자, 날짜, 태그, 권한, 색인 상태
- Actions: 요약, Wiki로 보내기, 태그 수정, 관련 문서 보기, 공유

수용 기준

- AI 답변의 Source Card 클릭 시 원문 위치로 이동한다.
- 새 파일 타입 추가는 Viewer Plugin으로 처리한다.

### F-10 Tag & Category

목적: 지식 분류와 탐색성을 높인다.

- AI 자동 태그: 업로드/동기화 시 문서 내용 기반 추천
- 수동 태그: 사용자가 추가/삭제/병합
- 카테고리: 조직 표준 분류 체계와 프로젝트별 분류 체계 병행
- 태그 품질 관리: 중복 태그 병합, 사용되지 않는 태그 정리, 추천 태그 승인
- 태그/카테고리 기반 Saved View 제공

수용 기준

- AI 추천 태그는 즉시 확정하지 않고 승인/수정 가능해야 한다.
- 카테고리 체계는 Admin에서 트리 형태로 수정 가능해야 한다.

### F-11 Wiki / Knowledge Base

목적: 검색 가능한 원자료를 업무 지식으로 정리하는 공간이다.

- 프로젝트 Wiki: 개요, 아키텍처, 용어집, FAQ, 회의록, 결정사항
- 문서에서 Wiki 생성: AI가 초안을 만들고 사용자가 승인/편집
- 블록/Markdown Editor: 템플릿, 목차, 링크, 문서 임베드
- 변경 이력과 승인 흐름
- Wiki 페이지도 검색/요약/RAG 대상에 포함

수용 기준

- Wiki의 각 페이지는 연결 문서와 출처를 유지한다.
- 템플릿은 프로젝트 유형별로 선택 가능해야 한다.

### F-12 CRM Link

목적: 고객 중심으로 지식을 묶는다.

- CRM Account, Contact, Deal, Activity와 Project/Document/Wiki 연결
- 고객 Timeline: 회의록, 제안서, 이슈, 계약, 프로젝트 변경사항
- 고객 검색: 고객명 입력 시 관련 프로젝트, 담당자, 문서, 최근 이슈 표시
- CRM 권한과 Knowledge Hub 권한의 매핑

수용 기준

- 고객 상세에서 관련 프로젝트와 최근 문서가 즉시 보인다.
- CRM 데이터가 없는 경우 수동 고객 엔티티를 만들 수 있다.

### F-13 Archive / Folder Tree

목적: 보관과 구조화 탐색을 제공한다.

- 프로젝트/고객/카테고리/폴더 트리 기반 보관
- 보관 상태: Active, Archived, Expired, Deleted Pending
- Retention Policy: 기간, 담당자 승인, 자동 보관, 삭제 보류
- Archive 검색: 기본 검색에서는 제외하되 옵션으로 포함

수용 기준

- 보관 문서는 기본 검색에서 제외 여부를 설정할 수 있다.
- 삭제 전 감사 로그와 복원 기간을 제공한다.

### F-14 Agent & Workflow

목적: Phase 3에서 지식 운영을 자동화한다.

- Weekly Briefing Agent: 프로젝트별 이번 주 변경사항과 리스크 요약
- Knowledge Gap Agent: 누락된 회의록, 미분류 문서, 오래된 Wiki 감지
- CRM Briefing Agent: 고객 미팅 전 관련 이슈와 자료 요약
- Wiki Update Agent: 새 문서 기반 Wiki 수정 제안
- Workflow: 승인 요청, 담당자 배정, 알림, 기록

수용 기준

- 에이전트 결과는 자동 반영하지 않고 승인/거절/수정 플로우를 제공한다.
- 워크플로우 단계와 알림 대상은 설정으로 변경 가능해야 한다.

### F-15 Admin & Governance

목적: 운영자가 제품 정책과 기능을 관리한다.

- Role/Permission: Owner, Admin, PM, Editor, Viewer, External
- Feature Flag: 메뉴/기능/AI 액션/커넥터 단위 활성화
- Prompt Registry: 기능별 프롬프트, 출력 포맷, 모델, temperature, 버전
- Connector Admin: 인증, 권한, 동기화 주기, 오류 처리
- Audit Log: 조회, 다운로드, 공유, AI 답변 생성, 설정 변경 기록

수용 기준

- 운영자는 개발 배포 없이 일부 기능 노출과 프롬프트 버전을 변경할 수 있어야 한다.
- 감사 로그는 검색 가능하고 CSV 내보내기를 지원한다.

### F-16 Analytics

목적: 사용성과 지식 품질을 측정한다.

- 검색 분석: 상위 검색어, 무결과 검색어, 클릭률, 출처 열람률
- 지식 품질: 미분류 문서, 중복 문서, 오래된 문서, 실패 Job
- AI 품질: 답변 피드백, 출처 오류, 근거 부족 비율
- 프로젝트 건강도: 문서 최신성, Wiki 업데이트, 태그 커버리지

수용 기준

- 관리자 대시보드에서 KPI를 주/월 단위로 확인한다.
- Analytics 이벤트는 표준 이벤트 스키마를 따른다.

## 8. 기능별 수정이 쉬운 설계 원칙

| 설계 요소 | 내용 | 수정 용이성 효과 |
| --- | --- | --- |
| Feature Registry | 기능의 key, label, route, nav, permission, flag, owner를 등록 | 메뉴/라우트/권한 변경 시 중앙 config만 수정 |
| Design Token | 색상, spacing, typography, radius, shadow를 token화 | 브랜드 변경이나 UI 리뉴얼 시 컴포넌트 수정 최소화 |
| Component Library | Button, Card, SourceCard, FilterBar, AI Panel, DataTable 등 공통화 | 화면별 중복 구현 방지 |
| Connector Adapter | testConnection, sync, normalize, webhook, permissionMap 인터페이스 | 새 외부 서비스 추가 시 공통 파이프라인 재사용 |
| Prompt Registry | 기능별 프롬프트, 출력 JSON schema, 모델, 버전, 실험군 관리 | 프롬프트 수정/롤백을 배포 없이 수행 |
| Pipeline Step | parse/chunk/embed/index/tag/summarize를 작업 단위로 분리 | 처리 로직 교체와 실패 재시도 용이 |
| Permission Policy | 역할, 프로젝트 권한, 문서 권한, 커넥터 권한을 정책화 | 기능별 권한 로직 중복 제거 |
| Event Schema | 검색, 클릭, AI 답변, 태그 수정, 업로드 등 이벤트 표준화 | Analytics와 Audit 재사용 |
| Feature Flag | 기능 노출, 베타, 조직별 활성화, 롤백 | Phase별 출시와 고객별 커스터마이징 가능 |

```ts
type FeatureModule = {
  key: string;                 // 예: search, project, crm, wiki
  label: LocalizedText;
  phase: 'P1' | 'P2' | 'P3';
  enabledByDefault: boolean;
  routes: RouteConfig[];
  nav?: NavConfig;
  permissions: PermissionKey[];
  settingsSchema?: JSONSchema;
  widgets?: DashboardWidget[];
  actions?: ActionConfig[];
  prompts?: PromptConfig[];
  events?: AnalyticsEventSpec[];
};
```

```
src/
├─ app/                       // route shell
├─ features/
│  ├─ search/
│  ├─ projects/
│  ├─ connectors/
│  ├─ wiki/
│  ├─ crm/
│  └─ admin/
├─ components/                // shared UI components
├─ design-tokens/
├─ lib/api/
├─ lib/permissions/
└─ registry/features.ts
```

```
backend/
├─ modules/
│  ├─ projects/
│  ├─ content/
│  ├─ ingestion/
│  ├─ search/
│  ├─ ai/
│  ├─ crm/
│  ├─ wiki/
│  └─ admin/
├─ connectors/
│  ├─ onedrive/
│  ├─ notion/
│  ├─ github/
│  ├─ website/
│  └─ crm/
├─ jobs/
├─ policies/
├─ prompts/
└─ events/
```

## 9. 데이터 모델

| Entity | 의미 | 주요 필드 |
| --- | --- | --- |
| workspace | 조직/테넌트 단위 | id, name, plan, settings |
| user | 사용자 | id, email, name, role, status |
| project | 프로젝트 지식베이스 | id, workspace_id, name, status, owner_id, customer_id |
| content_item | 문서/URL/이미지/웹페이지 등 원본 단위 | id, project_id, source_type, title, uri, status, metadata |
| content_version | 문서 버전 | id, content_id, version, checksum, storage_uri |
| chunk | RAG 검색용 청크 | id, content_id, text, location, token_count, metadata |
| embedding | 벡터 인덱스 참조 | chunk_id, model, vector_ref, created_at |
| tag | 태그 | id, name, type, created_by, normalized_name |
| category | 카테고리 트리 | id, parent_id, name, path, scope |
| content_tag | 문서-태그 관계 | content_id, tag_id, confidence, source |
| connector | 외부 서비스 연결 | id, type, auth_ref, sync_scope, status |
| sync_job | 동기화/색인 작업 | id, connector_id, status, started_at, error |
| crm_account | 고객사 | id, name, external_id, metadata |
| crm_contact | 고객 담당자 | id, account_id, name, email, role |
| relation | 문서/프로젝트/고객/위키 간 관계 | from_type, from_id, to_type, to_id, relation_type |
| wiki_page | Wiki 페이지 | id, project_id, title, body, status, source_refs |
| ai_run | AI 실행 기록 | id, feature_key, prompt_version, model, input_ref, output, citations |
| audit_log | 감사 로그 | actor_id, action, target_type, target_id, timestamp, metadata |

```
Project ──< ContentItem ──< Chunk ── Embedding
Project ──< WikiPage
CRMAccount ──< Project
ContentItem >──< Tag
ContentItem >── Category
Connector ──< SyncJob ──< ContentItem
AI_Run ──> ContentItem/Chunk citations
AuditLog ──> any target
```

## 10. API 및 이벤트 설계

| 도메인 | Endpoint | 목적 |
| --- | --- | --- |
| Projects | GET /projects, POST /projects, GET /projects/{id}, PATCH /projects/{id} | 프로젝트 생성/조회/수정 |
| Content | POST /content/upload, POST /content/url, GET /content/{id}, PATCH /content/{id} | 문서/URL 등록 및 메타데이터 관리 |
| Ingestion | POST /ingestion/jobs, GET /ingestion/jobs/{id}, POST /ingestion/jobs/{id}/retry | 수집/색인 작업 관리 |
| Search | POST /search, POST /search/saved, GET /search/suggestions | 검색/필터/저장 검색 |
| AI | POST /ai/answer, POST /ai/summary, POST /ai/compare, POST /ai/research | AI 답변/요약/비교/리서치 |
| Tags | GET /tags, POST /tags, PATCH /tags/{id}, POST /tags/merge | 태그 관리 |
| Categories | GET /categories/tree, POST /categories, PATCH /categories/{id} | 카테고리 트리 관리 |
| Connectors | GET /connectors, POST /connectors, POST /connectors/{id}/sync | 커넥터 연결/동기화 |
| Wiki | GET /wiki/pages, POST /wiki/pages, PATCH /wiki/pages/{id} | Wiki 페이지 관리 |
| CRM | GET /crm/accounts, GET /crm/accounts/{id}/timeline, POST /crm/link | 고객 및 연결 관리 |
| Admin | GET /admin/features, PATCH /admin/features/{key}, GET /admin/audit | 기능 플래그/감사 로그 |

### 10.1 표준 이벤트

| Event | 발생 시점 | 주요 속성 |
| --- | --- | --- |
| content_uploaded | 파일/URL 등록 완료 | user_id, project_id, content_id, source_type |
| ingestion_completed | 색인 완료 | content_id, chunks, duration_ms, parser_version |
| search_submitted | 검색 실행 | query, filters, result_count, latency_ms |
| source_opened | 출처 열람 | search_id, content_id, location |
| ai_answer_generated | AI 답변 생성 | feature_key, model, prompt_version, citations_count |
| tag_updated | 태그 수정 | content_id, old_tags, new_tags, source |
| wiki_published | Wiki 게시 | page_id, project_id, source_refs |
| connector_sync_failed | 커넥터 실패 | connector_id, error_code, retry_count |

## 11. AI/RAG 설계

- 데이터 수집: 업로드/커넥터/URL에서 원문과 메타데이터를 수집한다.
- 정규화: 파일 형식별 텍스트 추출, 이미지 OCR 옵션, HTML 정제, 중복 제거를 수행한다.
- 청킹: 문서 구조를 보존하고 제목/섹션/페이지/URL 위치 정보를 chunk metadata에 저장한다.
- 임베딩: 모델 버전, 생성 시점, 문서 버전 checksum을 함께 저장한다.
- 검색: 키워드, 벡터, 메타데이터 필터, 권한 필터, 리랭킹을 조합한다.
- 답변 생성: 상위 근거를 컨텍스트로 사용하되, 근거 부족 시 답변을 보류하거나 질문을 되묻는다.
- 출처 표시: 답변 문단별 Source Card를 연결하고 원문 위치로 이동시킨다.
- 피드백: 답변 품질과 출처 오류를 수집해 검색/프롬프트 개선에 사용한다.

```
Ingestion Pipeline
Source → Extract → Normalize → Deduplicate → Chunk → Embed → Index
      → Auto Tag/Category → Summary → Quality Check → Available for Search
```

### 11.1 Prompt Registry

| Prompt Key | 목적 | 입력 | 출력 |
| --- | --- | --- | --- |
| summary.project.v1 | 프로젝트 요약 | project_id, date_range, source_refs | overview, risks, recent_changes, next_actions |
| search.answer.v1 | 검색 답변 | query, chunks, filters | answer, citations, confidence, followups |
| tag.suggest.v1 | 태그 추천 | content_text, project_context | tags, confidence, reason |
| wiki.draft.v1 | Wiki 초안 | source_refs, template_type | markdown_body, source_links |
| agent.weekly_brief.v1 | 주간 브리핑 | project_id, changed_docs | summary, risks, actions, sources |

### 11.2 AI Guardrails

- 출처가 없는 내용은 “근거 부족”으로 표시한다.
- 사용자 권한이 없는 문서는 검색 컨텍스트에 포함하지 않는다.
- 고객/계약/개인정보 관련 답변은 원문 링크와 주의 문구를 함께 표시한다.
- AI 자동 수정은 기본적으로 제안 상태이며, Wiki/태그/카테고리 반영은 사용자 승인 후 적용한다.
- 모델, 프롬프트 버전, 검색 파라미터를 ai_run에 기록한다.

### 11.3 Azure AI Foundry 모델 연동 및 자동 프로비저닝

모든 AI 기능은 Copilot SDK를 통해 호출하되, 실제 모델 백엔드는 Azure AI Foundry에 배포된 모델을 사용한다. 앱 기동 시 모델 가용성을 점검해 AI 기능을 즉시 활성화하고, 사용 가능한 모델이 없으면 최신 GPT 계열 모델을 자동으로 생성·배포한다.

| 단계 | 동작 | 비고 |
| --- | --- | --- |
| 1. 탐지 | 앱/배포 부트스트랩 시 Azure AI Foundry 프로젝트의 모델 배포 목록을 조회 | 환경변수 `AZURE_AI_FOUNDRY_PROJECT`, `AZURE_AI_MODEL_DEPLOYMENT` 기준 |
| 2. 검증 | 지정된 모델 배포가 존재하고 호출 가능한지 헬스 체크 | Copilot SDK 세션 ping |
| 3. 활성화 | 모델이 있으면 AI 기능(F-06/F-08/F-14)을 즉시 ON | Feature Flag `ai.enabled = true` |
| 4. 자동 생성 | 모델이 없으면 최신 GPT 계열 우수 모델을 Azure AI Foundry에 자동 배포 | 기본값 `gpt-4o`(미가용 시 가용한 최신 GPT 계열로 폴백) |
| 5. 재검증 | 배포 완료 후 다시 헬스 체크하고 AI 기능 활성화 | 실패 시 “근거 부족/AI 비활성” 안내 |

- 기본 모델: 최신 GPT 계열의 우수 모델(예: `gpt-4o` 또는 그 이상)을 우선 선택하고, 지역/쿼터 제약 시 가용한 최신 GPT 계열 모델로 폴백한다.
- 모델 배포는 `azd` 프로비저닝 또는 Azure AI Foundry 배포 단계에서 IaC로 선언해 재현 가능하게 한다.
- 모델 종류·버전·temperature·출력 포맷은 Prompt Registry 및 Admin 설정에서 변경 가능하다.
- 자동 생성된 모델 배포와 모델 교체 이력은 audit_log에 기록한다.

## 12. 권한/보안/감사

| 항목 | 요구사항 |
| --- | --- |
| Auth | SSO/OAuth/SAML 연동 가능 구조. 초기에는 이메일 로그인/조직 초대 지원 |
| RBAC | Owner, Admin, PM, Editor, Viewer, External 역할 |
| Project ACL | 프로젝트별 멤버/역할/외부 공유 제한 |
| Document ACL | 원본 커넥터 권한과 Hub 권한을 모두 반영 |
| Search Security | 검색 전 필터와 검색 후 결과 필터 모두 적용 |
| Data Encryption | 전송/저장 암호화. 인증 토큰과 커넥터 자격증명은 Secret Store에 보관 |
| Audit | 조회, 다운로드, 공유, AI 생성, 설정 변경, 권한 변경 로그 |
| Retention | 보관/삭제/복원 기간 정책 및 관리자 승인 |

### 12.1 역할

| Role | 권한 요약 |
| --- | --- |
| Owner | 전체 설정, 과금/보안/관리자 지정 |
| Admin | 기능 플래그, 커넥터, 권한, 감사 로그, 프롬프트 관리 |
| PM | 프로젝트 생성/수정, 문서 관리, Wiki 승인 |
| Editor | 문서 업로드, 태그/카테고리 수정, Wiki 편집 |
| Viewer | 허용된 문서 검색/열람, AI 질문 |
| External | 초대된 범위 내 제한 열람/댓글 |

## 13. 비기능 요구사항

| 분류 | 요구사항 |
| --- | --- |
| Performance | 일반 검색 p95 2.5초 이내, AI 답변 첫 토큰/첫 응답 5초 이내 목표, 대용량 처리 Job은 비동기 |
| Scalability | Workspace/Project 단위 샤딩 또는 인덱스 파티션 전략 고려 |
| Reliability | 동기화 Job 재시도, 실패 큐, 장애 알림, 색인 상태 가시화 |
| Observability | API latency, job duration, error rate, search quality, token usage 모니터링 |
| Accessibility | 키보드 탐색, aria-label, 명확한 포커스, 색상 대비, reduced motion 옵션 |
| Localization | 한국어 우선, 영어 UI label 확장 가능 구조 |
| Browser | Chrome/Edge 최신 2개 major version 우선 지원 |
| Data Quality | 중복 문서, 오래된 문서, 미분류 문서, 실패 문서의 품질 대시보드 제공 |
| Cost Control | AI 사용량, 임베딩 처리량, 커넥터 Sync 빈도 제한과 월별 리포트 |

## 14. 지표와 성공 기준

| 영역 | 측정 지표 | 목표 예시 |
| --- | --- | --- |
| Adoption | 주간 활성 사용자, 프로젝트 생성 수, 커넥터 연결 수 | 런칭 후 4주 내 대상 팀 70% WAU |
| Search Success | 검색 후 출처 클릭률, 무결과 검색어 비율, 재검색률 | 출처 클릭률 40% 이상, 무결과 검색어 지속 감소 |
| AI Quality | 답변 유용함 피드백, 출처 오류 비율, 근거 부족 비율 | 유용함 70% 이상, 출처 오류 5% 이하 목표 |
| Knowledge Quality | 태그 커버리지, 카테고리 분류율, 오래된 Wiki 비율 | 핵심 프로젝트 문서 태그 커버리지 80% 이상 |
| Operational | 색인 실패율, Sync 실패율, 평균 처리 시간 | 정상 색인 95% 이상, 실패 원인 가시화 |
| Business Impact | 프로젝트 온보딩 시간, 고객 미팅 준비 시간, 자료 검색 시간 | 검색/준비 시간 30% 이상 감소 목표 |

## 15. 리스크와 오픈 이슈

| 리스크 | 설명 | 대응 |
| --- | --- | --- |
| 권한 누수 | 커넥터 원본 권한과 Hub 권한 불일치 | 검색 전/후 권한 필터, 권한 동기화 테스트, 감사 로그 |
| AI 환각 | 출처 없는 답변 또는 잘못된 요약 | Source-first UI, 근거 부족 표시, 피드백 루프, Prompt 평가 |
| 파싱 품질 | PDF/이미지/표 문서의 텍스트 추출 오류 | 파일 타입별 파서 플러그인, OCR 옵션, 원문 뷰어 검증 |
| 커넥터 유지보수 | 외부 API 변경과 인증 만료 | Adapter 구조, 모니터링, 오류 알림, 재인증 플로우 |
| 태그 혼잡 | 중복/유사 태그 증가 | 태그 병합, 표준 카테고리, 자동 추천 승인 |
| 비용 증가 | AI/임베딩/동기화 비용 증가 | 사용량 제한, 캐싱, 증분 처리, 관리자 리포트 |
| 복잡한 UI | 기능이 많아져 초보자에게 어려움 | Progressive Disclosure, 온보딩, 빈 상태 가이드, 역할별 메뉴 |

### 15.1 오픈 이슈

- 최초 지원할 CRM 제품 또는 내부 CRM 데이터 구조 확정 필요
- 외부 커넥터 우선순위: OneDrive, Notion, GitHub, Web, CRM 중 실제 1차 대상 확정 필요
- 문서 보안 등급과 외부 공유 정책 확정 필요
- Azure OpenAI, Azure AI Search, pgvector 등 실제 인프라 선택 확정 필요
- 프로젝트 템플릿 종류와 기본 카테고리 체계 확정 필요
- AI 답변 보존 기간, 감사 로그 보존 기간, 삭제 정책 확정 필요

## 16. 참고 UI/UX 기준

- Material Design 3 Navigation Rail Guidelines: mid-sized device navigation, primary destinations, adaptive navigation reference. https://m3.material.io/components/navigation-rail/guidelines
- Android Developers Adaptive Navigation: navigation bar/rail/drawer switching by window size. https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation
- Fluent 2 Design System: cross-platform enterprise design system principles. https://fluent2.microsoft.design/
- Fluent 2 Responsible AI: trustworthy, transparent, user-centered AI experiences. https://fluent2.microsoft.design/responsible-AI/
- Microsoft Learn Human-centered Design for Agents: consistent, accessible, trustworthy agent experiences. https://learn.microsoft.com/en-us/agents/design-guidelines/human-centered-design
- Nielsen Norman Group Generative UI and Outcome-Oriented Design: context-aware generated interfaces. https://www.nngroup.com/articles/generative-ui/

| 스케치 키워드 | PRD 반영 위치 |
| --- | --- |
| Hub / Search / Tag / Wiki / Category | Global Shell, Search, Tag & Category, Wiki 기능으로 반영 |
| Project Base / New Project / URL / Upload | Project Workspace와 Upload & URL Ingestion으로 반영 |
| OneDrive / Notion / GitHub / Website | Connect Center와 ConnectorAdapter 구조로 반영 |
| CRM / 고객 | CRM Link, 고객 Timeline, 고객 중심 검색으로 반영 |
| Search Summary / Research | AI Answer, Summary, Research Mode, Source-first UI로 반영 |
| 자동 태그/카테고리/AI Model/Azure | RAG Indexing, Prompt Registry, AI Guardrails, Azure 계열 인프라 선택지로 반영 |
| Dashboard | 개인/프로젝트 Dashboard와 AI Briefing으로 반영 |
| Folder Tree / Archive | Archive, Retention Policy, Folder Tree로 반영 |
