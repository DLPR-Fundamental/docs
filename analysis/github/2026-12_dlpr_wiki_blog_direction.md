# DLPR 지식 자산화 및 블로그 플랫폼 전체 방향성 (확정안)

> **문서 성격**: `DLPR-Fundamental`의 내부 지식 자산화(`DLPR-Wiki`)와 외부 소통 채널(`DLPR-Fundamental.github.io`) 구축을 위한 최종 아키텍처 방향성, 저장소 역할 분담, 기술 계약(Contract), 리스크 보완책 및 실행 로드맵 정리.  
> **선행 리서치**: [GitHub-Native Wiki & Blog 구축 방안 리서치](./2026-12_github_native_wiki_blog_research.md)  
> **작성일**: 2026-12-06

---

## 1. 배경과 핵심 철학

미팅에서 공유된 목표는 크게 세 가지입니다.

1. **내부 지식 자산화 (`DLPR-Wiki`)**: 논문 분석, 시뮬레이터(1차: Isaac Sim), 실험·Ablation 과정에서 팀이 공통으로 쓰는 지식을 한곳에 축적한다.
2. **외부 소통 창구 (`DLPR-Fundamental.github.io`)**: 위키의 지식을 바탕으로 정제된 기술 블로그를 운영해 외부와 소통한다. (UI/UX 레퍼런스: Docusaurus)
3. **연구 플랫폼 확장**: 향후 AI Agent, CI/CD와 연동해 지식의 수집·정리·활용을 자동화한다.

### 왜 "LLM-Wiki (Backend) + Docusaurus (Frontend)" 분리 구조인가?

- **AI가 모르는 '우리 팀의 실전 맥락'만 쌓는다**: 일반 개념·공식 문서 요약이 아니라, 실제 검증한 버전 조합, Docker/GPU/Headless/ROS 2 설정 레시피, 실패한 실험(Ablation)과 트러블슈팅 기록, 우리 연구 관점의 논문 해석에 집중합니다.
- **콘텐츠를 웹 프레임워크에서 분리한다**: 지식 원천(`DLPR-Wiki`)을 특정 웹 프레임워크(Docusaurus, Jekyll 등)에 종속시키지 않고 **순수 마크다운 기반 LLM-Wiki**로 유지하면, ① 연구원·AI 에이전트 모두가 읽기/쓰기 쉽고, ② 1차 웹사이트는 무료 **GitHub Pages**로 띄운 뒤 추후 별도 자체 웹서비스나 연구 플랫폼으로 확장·교체할 때도 지식 자산이 그대로 유지됩니다.

---

## 2. 확정된 전체 아키텍처 (3-Repo 구조)

```mermaid
flowchart TB
  subgraph DOCS["1. DLPR-Fundamental/docs (Governance · Meta)"]
    D1["analysis/ · plans/ · adr/<br/>플랫폼 설계, 리서치, 의사결정 기록"]
  end

  subgraph BE["2. DLPR-Fundamental/DLPR-Wiki (Backend: 순수 Markdown / LLM-Wiki)"]
    direction TB
    RAW["raw/<br/>원천 메모 · 논문 클리핑 · 실험 로그<br/>(Public-safe 스테이징 · 웹 미배포)"]
    WIKI["wiki/<br/>사람 & AI가 컴파일한 정제 지식<br/>(simulators / papers / experiments / foundations)"]
    BLOG["blog/<br/>외부 소통용 블로그 원문"]
    TPL["templates/ · AGENTS.md · CONTRIBUTING.md"]
    RAW -->|"사람 & AI 컴파일 (PR 리뷰)"| WIKI
    WIKI -->|"스토리텔링 · 외부 공개"| BLOG
  end

  subgraph FE["3. DLPR-Fundamental/DLPR-Fundamental.github.io (Frontend: GitHub Pages)"]
    SYNC["scripts/sync-content.mjs<br/>wiki/ · blog/ 수신 및 전처리"] --> DOCU["Docusaurus v3 빌드<br/>/wiki/ + /blog/ + KaTeX + Mermaid + 검색 + llms.txt"]
    DOCU --> PAGES["GitHub Pages 무료 호스팅<br/>https://dlpr-fundamental.github.io/"]
  end

  WIKI -->|"Actions 동기화 (raw/ 제외)"| SYNC
  BLOG -->|"Actions 동기화"| SYNC
  BE -. "로컬 클론 · llms.txt · MCP" .-> AI["AI Agents / 향후 자체 연구 플랫폼"]
```

### 저장소별 역할 분담 요약

| 저장소 | 역할 | 포함 내용 | 웹 배포 |
| :--- | :--- | :--- | :---: |
| **`DLPR-Fundamental/docs`** | **조직 메타 · 설계 · 의사결정 (Governance)** | • 아키텍처 리서치(`analysis/`)<br>• 플랫폼 설계·계약 문서(`plans/`)<br>• 주요 의사결정 기록(ADR) | ❌ |
| **`DLPR-Fundamental/DLPR-Wiki`** | **Backend — Headless LLM-Wiki (단일 콘텐츠 원천)** | • `raw/`: 원천 메모/로그 (웹 미노출)<br>• `wiki/`: 정제된 위키 지식 + co-located 이미지<br>• `blog/`: 블로그 포스트 원문 + `authors.yaml`<br>• `templates/`, `AGENTS.md`, `CONTRIBUTING.md`<br>• **웹 프레임워크 코드(`package.json` 등) 일체 없음** | ✅ (`wiki/` + `blog/`만 Frontend가 소비) |
| **`DLPR-Fundamental/DLPR-Fundamental.github.io`** | **1차 Frontend — Docusaurus v3 + GitHub Pages** | • Docusaurus 테마, 랜딩 UI, 빌드/동기화 스크립트, 배포 워크플로우<br>• 자체 `.md` 콘텐츠를 두지 않고 `DLPR-Wiki`를 소비하는 순수 렌더러<br>• 경로 매핑: `/wiki/`(`DLPR-Wiki/wiki`), `/blog/`(`DLPR-Wiki/blog`)<br>• 추후 별도 웹서비스 구축 시 교체/확장 가능한 레이어 | ✅ (`https://dlpr-fundamental.github.io/`) |

> **URL 경로 설계 (`/wiki/` vs 저장소명 `DLPR-Wiki`)**:  
> GitHub Pages는 `<org>.github.io/<레포명>/`을 개별 프로젝트 사이트 주소로 예약합니다. 따라서 저장소명은 **`DLPR-Wiki`**로 유지하고 웹사이트 내 위키 경로는 **`/wiki/`**(`routeBasePath: 'wiki'`)로 분리해 라우팅 충돌을 원천 차단합니다. (`DLPR-Wiki` 자체 GitHub Pages는 비활성화 유지.)

> **왜 GitHub 자체 Wiki 탭(`.wiki.git`)을 백엔드 원천으로 쓰지 않나요?**  
> GitHub Wiki 탭은 ① 하위 폴더 계층 불가(Flat Namespace로 동일 파일명 충돌), ② Pull Request·코드 리뷰·CI 검사 불가, ③ AI 에이전트 초안 PR 워크플로우 불가, ④ YAML Frontmatter가 페이지 상단 표로 노출되는 한계 때문에 백엔드로 부적합합니다.  
> 대신 **`DLPR-Wiki`의 `main` 브랜치 마크다운**을 단일 원본(SSOT)으로 운영하며, 팀원 편의를 위해 필요할 때만 `wiki/` 내용을 GitHub Wiki 탭으로 **단방향 자동 미러링**하는 방식을 선택적으로 붙일 수 있습니다.

---

## 3. Backend (`DLPR-Wiki`) 세부 설계 및 LLM-Wiki 운영 흐름

### 3.1 디렉토리 구조 (예정)

```text
DLPR-Wiki/
├── AGENTS.md                       # AI 에이전트용 작성·컴파일·안전 규칙
├── CONTRIBUTING.md                 # 팀원 기여 가이드 (PR 흐름, 검증 기준)
├── README.md                       # 저장소 개요 및 웹사이트/블로그 링크
├── raw/                            # [비배포] 원천 노트, 논문/실험 메모 (Public-safe 필수)
│   ├── simulators/
│   ├── papers/
│   └── experiments/
├── wiki/                           # [웹 배포] 사람과 AI가 정제한 구조화 지식
│   ├── index.md                    # Wiki 대문
│   ├── simulators/
│   │   ├── index.md
│   │   └── isaac-sim/              # 1차 우선 구축 영역
│   │       ├── index.md            # 개요 & 팀 표준 버전 매트릭스
│   │       ├── installation.md     # 설치 및 Docker 환경
│   │       ├── headless-streaming.md
│   │       ├── ros2-integration.md
│   │       ├── troubleshooting.md
│   │       └── img/                # 문서 옆 co-located 이미지
│   ├── papers/
│   │   ├── index.md
│   │   ├── manipulation/
│   │   ├── autonomous-driving/
│   │   └── vision/
│   ├── experiments/
│   │   ├── index.md
│   │   └── rdt-1b/                 # 예: RDT-1B Ablation 기록 등
│   └── foundations/
│       └── index.md                # Docker/GPU, 데이터셋 포맷, 학습 인프라 공통
├── blog/                           # [웹 배포] 외부 소통용 블로그 포스트
│   ├── authors.yaml                # 작성자 프로필 (Frontend가 소비)
│   └── YYYY-MM-DD-post-slug/
│       ├── index.md
│       └── cover.png               # 포스트 폴더 내 co-located 이미지
├── templates/                      # 환경 세팅 / 논문 리뷰 / 실험 로그 / 트러블슈팅 / 블로그 템플릿
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        ├── validate.yml            # Frontmatter, 대용량 파일, Frontend Dry-run 빌드 검사
        └── notify-frontend.yml     # main 머지 시 github.io 배포 트리거
```

### 3.2 지식 축적 워크플로우 (Human + AI Agent)

1. **수집 (`raw/`)**: 논문 클리핑, 실험 중 겪은 에러 로그, 세팅 메모를 부담 없이 `raw/`에 기록합니다. (단, 대용량 PDF/영상은 커밋하지 않고 링크로 남김.)
2. **컴파일 (`raw/ → wiki/`)**: AI 에이전트(또는 작성자)가 `raw/` 메모를 `templates/` 규격에 맞게 구조화된 `wiki/` 문서로 컴파일해 PR로 올립니다.
3. **검증 및 머지**: 작성자/팀원이 명령어 실행 결과·버전·수치를 직접 검증하고 `status: verified` 및 `last_verified`를 기입해 머지합니다.
4. **외부 발행 (`wiki/ → blog/`)**: 충분히 정리된 주제나 프로젝트 회고는 `blog/` 글로 스토리텔링해 작성하며, 기술 상세는 `wiki/` 문서를 참조 링크로 연결합니다.

---

## 4. Backend ↔ Frontend 기술 계약 (Contract)

`DLPR-Wiki`(순수 마크다운)와 `DLPR-Fundamental.github.io`(Docusaurus v3)가 충돌 없이 병렬 개발·운영되도록 아래 6가지 계약을 표준으로 고정합니다.

1. **CommonMark 우선 (`format: 'detect'`)**
   - Frontend의 Docusaurus는 `markdown: { format: 'detect' }`로 설정합니다.
   - `.md` 파일은 표준 CommonMark/GFM으로 파싱되므로 `std::vector<int>`, `<TAG>`, `{key: val}` 같은 코드·명령어 표기 때문에 빌드가 깨지지 않으며, KaTeX 수식(`$...$`, `$$...$$`), Mermaid, Docusaurus Admonition(`:::tip`, `:::warning`)도 그대로 렌더링됩니다.
2. **프레임워크 비종속 폴더 구조 (`_category_.json` 미사용)**
   - `DLPR-Wiki`에는 Docusaurus 전용 `_category_.json`을 두지 않습니다.
   - 각 폴더의 `index.md` Frontmatter(`title`, `sidebar_position` 또는 `order`)만 보고 Frontend의 `sync-content.mjs`가 빌드 시점에 사이드바 구조를 생성합니다.
3. **표준 YAML Frontmatter 스키마**
   - `wiki/` 모든 문서 필수 필드: `title`, `description`, `tags`, `status`(`draft | active | verified | deprecated`), `last_verified`(`YYYY-MM-DD`).
   - `blog/` 포스트 필수 필드: `title`, `description`, `authors`, `tags`, `date` (또는 폴더/파일명 `YYYY-MM-DD-slug`).
4. **이미지/에셋 Co-location 규칙**
   - 루트 공통 `assets/` 폴더 대신 **문서와 같은 폴더(예: `./img/diagram.png` 또는 포스트 폴더 내 `./cover.png`)**에 이미지를 둡니다.
   - GitHub 웹 UI, VS Code, Obsidian, Docusaurus 모두에서 경로 변환 없이 동일하게 렌더링됩니다.
5. **표준 상대 링크 + Blog→Wiki 교차 링크 자동 변환**
   - `DLPR-Wiki` 내부에서는 `[[wikilink]]`를 쓰지 않고 **표준 마크다운 상대 경로**만 사용합니다.
   - 특히 `blog/`에서 `wiki/` 문서를 참조할 때는 `DLPR-Wiki` 기준 상대 경로(`../wiki/simulators/isaac-sim/index.md`)로 작성하고, Frontend의 `sync-content.mjs`가 빌드 직전 Docusaurus URL(`/wiki/simulators/isaac-sim`)로 자동 치환합니다. (Docusaurus는 `docs`와 `blog`가 별도 플러그인이라 상대 파일 경로를 직접 쓰면 빌드가 깨지기 때문.)
6. **원본 직결 수정 링크 & 검증일 표시**
   - Docusaurus의 `editUrl` 콜백을 연결해, 웹사이트의 **"이 페이지 수정하기"** 클릭 시 `DLPR-Fundamental.github.io`가 아니라 **`DLPR-Wiki`의 원본 `.md` 편집 화면**으로 바로 이동시킵니다.
   - 복사본에는 Git 커밋 히스토리가 없으므로 Docusaurus 기본 Git 날짜(`showLastUpdateTime`) 대신 문서 Frontmatter의 **`last_verified` 기준**으로 최신성을 관리합니다.

---

## 5. 사전 재검토로 도출된 핵심 리스크와 보완 대책

| 리스크 / 헛점 | 원인 | 확정된 보완 대책 |
| :--- | :--- | :--- |
| **1. Public 레포 내 `raw/` 보안 착각** | `DLPR-Wiki`는 Public 저장소이므로 `raw/`가 웹사이트에 안 나가도 GitHub에서는 누구나 열람 가능 | `raw/`는 "비공개 공간"이 아니라 **Public-safe 스테이징**으로 정의. 사내 IP/인프라·미공개 데이터·기밀은 별도 Private 저장소로 격리 |
| **2. 2-Step 빌드 실패** | `DLPR-Wiki`에는 Docusaurus가 없어, PR은 통과했는데 `github.io` 빌드가 깨질 수 있음 (예: `raw/` 파일 링크, 수식/링크 오류) | `DLPR-Wiki` PR CI(`validate.yml`)에서 **Public인 `DLPR-Fundamental.github.io`를 체크아웃해 Docusaurus 테스트 빌드(Dry-run)를 PR 단계에서 함께 실행** |
| **3. `blog/ → wiki/` 링크 깨짐** | Docusaurus `blog`와 `docs` 플러그인 간 상대 파일 경로 미지원 | `DLPR-Wiki`에서는 표준 상대 경로(`../wiki/...`) 유지, `sync-content.mjs`가 `/wiki/...` URL로 자동 치환 + PR Dry-run으로 검증 |
| **4. `assets/` 상대 경로 오류** | 루트 `assets/`를 `static/`으로 복사하면 Docusaurus가 상대 경로(`../../../assets/...`)를 해석하지 못함 | 루트 `assets/`를 두지 않고 **문서 옆 `./img/` Co-location 규칙** 강제 |
| **5. `repository_dispatch` PAT 만료** | Cross-repo 트리거용 개인 Fine-grained PAT 만료 시 자동 배포 중단 위험 | **`repository_dispatch`(즉시) + 일간 `schedule(cron)` + 수동 `workflow_dispatch`** 3중 안전망 구성 |
| **6. `INDEX.md` 병합 충돌** | 다인 PR 협업 시 공통 인덱스 파일 동시 수정으로 Conflict 빈발 | 수동 `INDEX.md` 편집을 강제하지 않고 폴더/Frontmatter 기반 **자동 인덱스(`llms.txt`·카테고리 인덱스) 생성** |
| **7. 저장소 비대화 & AI 슬롭** | 논문 PDF/영상 커밋으로 Git 용량(1GB 한도) 초과, 미검증 AI 요약 난립 | CI에서 **대용량/바이너리(`.pdf`, `.mp4`, `> 2MB`) 차단**, `status: draft \| verified` 및 PR 실행 검증 체크리스트 적용 |

---

## 6. 단계별 실행 로드맵

| 단계 | 대상 저장소 | 주요 작업 | 완료 기준 |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br/>설계 및 거버넌스 확정 | `DLPR-Fundamental/docs` | • 리서치 & 전체 방향성 문서 정리 *(현재 단계)*<br>• `docs/README.md` 및 저장소 설명을 Governance/Design 용도로 정비<br>• `plans/`에 Backend↔Frontend 상세 계약서 작성 | 팀 공유 및 아키텍처 합의 완료 |
| **Phase 2**<br/>Backend 구축 & 1차 콘텐츠 | `DLPR-Fundamental/DLPR-Wiki` | • 순수 마크다운 LLM-Wiki 구조(`raw/`, `wiki/`, `blog/`, `templates/`) 세팅<br>• `AGENTS.md`, `CONTRIBUTING.md`, PR 템플릿, `validate.yml` 구축<br>• **Isaac Sim 1차 목차** 및 템플릿 배치 (다음 주 작업 연계) | 민규님 등 팀원이 바로 마크다운 PR을 올릴 수 있는 상태 |
| **Phase 3**<br/>1차 Frontend 구축 & 배포 | `DLPR-Fundamental/DLPR-Fundamental.github.io` | • 저장소 생성 및 Docusaurus v3(TypeScript) 초기 세팅<br>• `sync-content.mjs`(전처리·링크 변환·`llms.txt` 생성) 구현<br>• GitHub Pages + 3중 배포 트리거 + `DLPR-Wiki` PR Dry-run 연동<br>• 1호 블로그 포스트 연결 | `https://dlpr-fundamental.github.io/` 라이브 오픈 |
| **Phase 4**<br/>연구 플랫폼 확장 | 전체 | • GitHub Discussions + Giscus 블로그 댓글 연동<br>• `llms.txt` / MCP 기반 DLPR 전용 연구 에이전트 연결<br>• 논문 링크/실험 로그 → `wiki/` 초안 PR 자동 생성 워크플로우<br>• `last_verified` 기준 오래된 문서 자동 알림(Stale check) | 지식 생산·검증·소비 선순환 정착 |
