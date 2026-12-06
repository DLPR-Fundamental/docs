# DLPR-Wiki & GitHub Blog 구축 방안 리서치 (GitHub-Native 중심)

> **결론 및 확정 방향**: 논의 결과를 바탕으로 **`DLPR-Wiki`(순수 마크다운 LLM-Wiki Backend) + `DLPR-Fundamental.github.io`(Docusaurus v3 GitHub Pages Frontend) + `docs`(Governance/Design)**의 3-Repo 분리 아키텍처로 최종 확정했습니다.  
> 확정된 상세 구조와 리스크 보완책은 [DLPR 지식 자산화 및 블로그 플랫폼 전체 방향성](./2026-12_dlpr_wiki_blog_direction.md) 문서를 참고하세요.

> **목적**: 별도 서버 호스팅 없이 **GitHub이 무료로 제공하는 네이티브 기능**을 최대한 활용해,  
> ① 내부 지식 자산화(`DLPR-Wiki`) · ② 외부 소통 블로그 · ③ 향후 AI Agent/CI-CD 연구 플랫폼 확장을 모두 만족하는 구조를 비교·검토합니다.

---

## 1. GitHub이 무료로 제공하는 네이티브 구성요소 정리

`DLPR-Fundamental`의 `DLPR-Wiki`는 **Public 저장소**이므로, GitHub Free 플랜 기준 아래 기능을 모두 **무료**로 사용할 수 있습니다.

| GitHub 기능 | 핵심 역할 | 장점 | 반드시 알아야 할 제약/특징 |
| :--- | :--- | :--- | :--- |
| **GitHub Wiki** (`.wiki.git`, Gollum 엔진) | 저장소 내 `Wiki` 탭에 바로 문서 작성 | • 설정 0, 브라우저에서 즉시 편집<br>• `_Sidebar.md` / `_Footer.md` 지원<br>• **Mermaid, LaTeX 수식(`$...$`) 기본 렌더링** | • **Pull Request / 리뷰 불가** (쓰기 권한자면 즉시 라이브 반영)<br>• 브랜치/버전 분리 불가, CI 사전 검증 불가<br>• 파일 구조가 실질적으로 평면(flat)이며 GitHub 검색 노출·SEO가 약함<br>• 고유 링크 문법(`[[Page]]`) 사용 시 다른 도구와 비호환 |
| **Repo Markdown** (`docs/` 폴더 + `README.md`) | 저장소 본문에 마크다운으로 지식 축적 | • **PR 리뷰, Branch Protection, CI 검사** 완벽 지원<br>• 폴더 계층 자유, Mermaid/LaTeX/Alerts 지원<br>• **AI Agent(PR 자동 생성, Git 조작)에 가장 친화적** | • GitHub 기본 UI는 파일 탐색기 형태라 외부 독자용 사이드바/통합검색/블로그 경험은 별도 Pages 렌더러 필요 |
| **GitHub Pages** (`github.io`) | **무료 정적 웹 호스팅** (서버 관리 불필요) | • 조직 사이트(`https://dlpr-fundamental.github.io`, 1개) 및 프로젝트 사이트(`.../DLPR-Wiki`, 레포당 1개) 무료 제공<br>• 사이트 1GB / 월 트래픽 100GB 무료<br>• 커스텀 도메인 + HTTPS 자동 지원 | • 무료 플랜은 **Public 저장소 전용**<br>• **Native Jekyll** 방식(설정 0, 단 플러그인 제한·구버전)과 **GitHub Actions 빌드** 방식(모든 정적 사이트 생성기 지원) 중 선택 |
| **GitHub Actions** | 빌드, 동기화, 검증, AI 자동화 | • **Public 저장소는 러너 사용량 무제한 무료**<br>• `push`, `pull_request`뿐 아니라 Wiki 수정 이벤트(`gollum`)도 트리거 가능 | • Actions 워크플로우 YAML 관리 필요 |
| **GitHub Discussions** (+ Giscus) | Q&A, 논문 토론, 블로그 댓글 | • 외부 댓글 DB 없이 GitHub 계정으로 블로그 댓글(Giscus) 및 논문 토론 스레드 운영 | • 저장소 설정에서 Discussions 1회 활성화 필요 |

> [!IMPORTANT]
> **"Docusaurus는 직접 호스팅해야 한다"에 대한 사실 확인**  
> Docusaurus(및 Hugo, MkDocs, VitePress, Jekyll)는 Node/Ruby 서버를 상시 띄우는 방식이 아니라 **빌드 결과물(정적 HTML/CSS/JS)을 GitHub Pages에 올려 무료 호스팅**합니다. 즉 **인프라 관점에서는 GitHub Blog(Jekyll)와 완전히 똑같은 GitHub Pages 호스팅**을 사용합니다. 차이는 *"GitHub Pages가 내부에서 Jekyll로 자동 빌드하느냐(설정 0)"* vs *"GitHub Actions가 정적 사이트를 빌드해 GitHub Pages에 올리느냐(양식·플러그인 자유)"*입니다.

---

## 2. DLPR 목표에 맞춘 4가지 GitHub-Native 아키텍처 후보

```mermaid
flowchart TB
  subgraph A["안 A: GitHub Wiki + 별도 GitHub Blog (Jekyll)"]
    A1["DLPR-Wiki<br/>(Wiki 탭 직접 편집)"] -. "링크" .-> A2["DLPR-Fundamental.github.io<br/>(GitHub Pages / Jekyll)"]
  end

  subgraph B["안 B: Repo Docs 원본 + Wiki 탭 자동 동기화 + GitHub Blog"]
    B1["DLPR-Wiki (docs/ 폴더)<br/>PR 리뷰 · CI · AI Agent"] -->|"Actions 자동 미러링"| B2["DLPR-Wiki (Wiki 탭)<br/>가벼운 열람용"]
    B1 -. "선별 발행 / 링크" .-> B3["DLPR-Fundamental.github.io<br/>(외부 블로그)"]
  end

  subgraph C["안 C: 단일 저장소 + GitHub Pages 통합 (Docusaurus 스타일)"]
    C1["DLPR-Wiki 또는 DLPR-Fundamental.github.io<br/>docs/(Wiki) + blog/(Blog)"] -->|"GitHub Actions"| C2["GitHub Pages 단일 사이트<br/>Wiki + Blog + 검색 + llms.txt"]
  end

  subgraph D["안 D: 2-Repo 분리 (지식 뱅크 + 공식 포털/블로그)"]
    D1["DLPR-Wiki<br/>순수 마크다운 지식 뱅크"] -->|"Actions로 정제 문서 동기화"| D2["DLPR-Fundamental.github.io<br/>공식 포털 + Blog (Pages)"]
  end
```

### 안 A. GitHub 자체 Wiki 탭 + 별도 GitHub Blog (`DLPR-Fundamental.github.io`, Jekyll)
- **구성**: 내부 지식은 `DLPR-Wiki`의 **GitHub Wiki 탭**에서 바로 작성하고, 외부 블로그는 `DLPR-Fundamental.github.io` 레포에 GitHub Pages 기본 Jekyll 테마(예: Chirpy, Minimal Mistakes, Just the Docs)로 운영.
- **장점**:
  - 초기 세팅이 가장 단순하고 Git/프론트엔드 지식이 없어도 브라우저에서 바로 위키 작성 가능.
  - Wiki와 외부 블로그가 물리적으로 분리되어 심리적 부담이 적음.
- **단점 / 리스크**:
  - GitHub Wiki는 **PR 리뷰와 CI 검증이 불가능**해 오타/깨진 링크/민감정보 유입 통제가 어려움.
  - **AI Agent 확장성 제약**: 향후 AI가 논문 요약이나 실험 정리 초안을 만들어 **PR로 올리고 팀원이 리뷰 후 머지**하는 흐름을 만들기 까다로움(`.wiki.git`에 직접 커밋해야 함).
  - Docusaurus처럼 Wiki와 Blog를 매끄럽게 넘나드는 UX를 Jekyll 기본 테마만으로 구현하려면 커스터마이징 비용이 발생.

### 안 B. Repo Markdown(`docs/`)을 원본으로 두고 → GitHub Wiki 탭 자동 동기화 + GitHub Blog
- **구성**: `DLPR-Wiki` 저장소 본문의 `docs/` 폴더를 **단일 원본(SSOT)**으로 두고 PR/CI로 관리하되, `main` 머지 시 GitHub Actions(`wiki-sync-action` 등)가 자동으로 **GitHub Wiki 탭**에 미러링. 외부 블로그는 `DLPR-Fundamental.github.io`로 운영.
- **장점**:
  - PR 리뷰, CI 검증, AI Agent 초안 PR 생성 등 **Git/Actions 생태계를 100% 활용**하면서도, 열람자는 익숙한 GitHub Wiki 탭을 그대로 볼 수 있음.
  - 웹에서 Wiki 탭을 직접 수정해도 `gollum` 이벤트로 역동기화 가능(단, 충돌 관리 주의 필요).
- **단점 / 리스크**:
  - 동기화 파이프라인(특히 양방향 동기화 시 충돌 및 무한 루프 방지) 유지보수 포인트가 생김.
  - 결국 블로그와 위키가 두 UI로 나뉘어 Docusaurus형 통합 탐색 경험은 약함.

### 안 C. 단일 저장소 + GitHub Pages 통합 운영 (Docusaurus 스타일 양식, 100% GitHub 무료 호스팅)
- **구성**: 하나의 저장소(`DLPR-Fundamental.github.io` 또는 `DLPR-Wiki`) 안에 `docs/`(Wiki)와 `blog/`(Blog)를 함께 두고, GitHub Actions로 빌드해 **GitHub Pages**에 무료 배포. (도구 후보: **Docusaurus**, **MkDocs Material**, **VitePress**, **Jekyll + Docs/Blog 테마**)
- **장점**:
  - **서버 호스팅 0원** (전부 GitHub Pages + Public Actions 무제한 무료).
  - 미팅에서 레퍼런스 삼은 **Docusaurus 양식(좌측 계층 사이드바 + 우측 목차 + 검색 + 수식/다이어그램 + 블로그 피드)**을 커스터마이징 없이 그대로 사용.
  - PR 리뷰, 링크 검사 CI, AI Agent 초안 PR, `llms.txt` 자동 생성까지 **연구 플랫폼 확장에 가장 매끄러움**.
- **단점 / 리스크**:
  - 팀원이 로컬 미리보기를 하려면 Node(또는 Python/MkDocs) 실행이 필요(단, GitHub 웹 UI에서 `.md` 파일만 수정해 PR 올리면 CI가 자동 검증하므로 필수는 아님).
  - GitHub 자체 Wiki 탭은 비활성화(또는 Pages 링크 안내만 유지)해야 혼선을 방지.

### 안 D. 2-Repo 분리형: `DLPR-Wiki`(순수 마크다운 지식 뱅크) + `DLPR-Fundamental.github.io`(공식 포털 & 블로그)
- **구성**:
  - `DLPR-Wiki`: 웹 프레임워크 코드(Node/React/Ruby 등) 없이 **오직 마크다운 문서와 이미지·실험 노트**만 깨끗하게 모아두는 순수 지식 저장소. (필요 시 GitHub Wiki 탭 미러링도 가능)
  - `DLPR-Fundamental.github.io`: 팀 공식 웹 포털 + 블로그 전용 저장소. GitHub Pages로 배포하며, 필요 시 Actions로 `DLPR-Wiki`의 공개 가능한 문서만 끌어와(또는 서브모듈/워크플로우로) 웹사이트로 렌더링.
- **장점**:
  - 연구원들이 문서를 올리는 `DLPR-Wiki`가 **프레임워크 잡음 없이 100% 순수 마크다운**으로 유지됨 (진입 장벽 매우 낮음 + 장기적으로 웹 도구를 바꿔도 지식 자산이 독립적).
  - 팀 공식 주소 `https://dlpr-fundamental.github.io`를 브랜드/외부 소통 허브로 깔끔하게 가져갈 수 있음.
- **단점 / 리스크**:
  - 저장소 2개를 연동하는 초기 설계와 동기화 규칙을 정해야 함.

---

## 3. 한눈에 보는 핵심 기준 비교표

| 평가 기준 | 안 A<br/>(Wiki 탭 + Jekyll Blog) | 안 B<br/>(Repo 원본 → Wiki 동기화 + Blog) | 안 C<br/>(단일 레포 + GitHub Pages 통합) | 안 D<br/>(순수 마크다운 Wiki + 별도 Pages 포털) |
| :--- | :---: | :---: | :---: | :---: |
| **GitHub 100% 무료 호스팅** | ✅ | ✅ | ✅ | ✅ |
| **초기 세팅 단순함** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ |
| **작성 진입 장벽 낮음** | ⭐⭐⭐ (웹 즉시 편집) | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ (순수 `.md`) |
| **PR 리뷰 / CI 품질 관리** | ❌ (Wiki 불가) | ✅ | ✅ | ✅ |
| **Docusaurus 스타일 통합 UX** | ⭐ | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ (포털 측) |
| **외부 블로그·SEO·댓글(Giscus)** | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **AI Agent 연구 플랫폼 확장성** | ⭐ (Wiki 제약 큼) | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ (지식 분리 최적) |

---

## 4. 리서치에서 드러난 핵심 함정 (미리 피해야 할 것)

1. **GitHub Wiki를 '유일한 원본'으로 쓰면 나중에 발목이 잡힘**
   - 팀 비전에 **"AI Agent + CI/CD 연동 연구 플랫폼"**이 명시되어 있습니다. GitHub Wiki는 PR/CI가 없고 검색도 약해, 에이전트가 초안을 올리고 사람이 검토하는 파이프라인과 궁합이 나쁩니다.
   - GitHub Wiki 탭을 꼭 쓰고 싶다면 **안 B처럼 Repo Markdown을 원본으로 두고 Wiki 탭으로 자동 동기화**하는 쪽이 훨씬 안전합니다.
2. **Wiki 전용 링크 문법(`[[Page Name]]`)은 피해야 함**
   - GitHub Wiki의 `[[...]]` 링크는 Jekyll·Docusaurus·MkDocs 어디에서도 기본 호환되지 않습니다. 어떤 안을 고르든 **표준 마크다운 상대 링크(`[제목](./path.md)`)**를 쓰면 나중에 도구를 바꿔도 문서 자산이 그대로 살아남습니다.
3. **도메인 전략: `DLPR-Fundamental.github.io` 활용 여부**
   - 프로젝트 사이트(`https://dlpr-fundamental.github.io/DLPR-Wiki`)보다 조직 사이트(`https://dlpr-fundamental.github.io`)가 외부 소통용 블로그·팀 포털 주소로 훨씬 깔끔합니다.
   - `DLPR-Fundamental.github.io`를 블로그/포털로 쓰면서 `DLPR-Wiki`를 지식 저장소로 연결할지(안 D), 아니면 `DLPR-Wiki` 자체에서 GitHub Pages를 켤지(안 C)를 먼저 정하면 구조가 깔끔해집니다.
4. **지식(콘텐츠)과 표현(웹 프레임워크)의 결합도**
   - 아직 "DLPR-Wiki를 정확히 어떻게 쓸지" 탐색 중인 단계라면, **문서 작성 형식(순수 마크다운 + 표준 Frontmatter + 폴더 구조)**을 먼저 합의하고, 렌더링 방식(GitHub Wiki 탭 vs Jekyll vs Docusaurus on GitHub Pages)은 교체 가능한 레이어로 두는 것이 가장 리스크가 작습니다.

---

## 5. 다음 단계로 넘어가기 전 정해야 할 4가지 질문

1. **원본 문서 관리 방식**: 브라우저 즉시 편집(GitHub Wiki 탭 직접 수정)이 우선인가요, 아니면 PR 리뷰·CI·AI 에이전트 연동을 위해 **Repo 내 마크다운(`docs/`)**을 원본으로 두는 게 우선인가요?
2. **저장소 구성**: `DLPR-Wiki` **1개 저장소**에서 Wiki + Blog를 같이 돌릴까요, 아니면 `DLPR-Fundamental.github.io` **블로그 저장소를 별도**로 두는 쪽이 자연스러울까요?
3. **GitHub Pages 렌더링 방식**: GitHub Pages 위에서 **① Native Jekyll** / **② Docusaurus (Actions 정적 배포)** / **③ 일단 순수 마크다운(+ 선택적 GitHub Wiki 탭)으로 시작 후 추후 Pages 연결** 중 어느 쪽이 현재 팀 여건에 맞나요?
4. **다음 주 Isaac Sim 1차 작업의 형태**: 민규님이 다음 주에 올릴 1차 결과물은 *"웹사이트 배포까지 된 상태"*여야 하나요, 아니면 *"순수 마크다운 구조로 내용이 먼저 정리된 상태"*여도 충분한가요?
