# DLPR-Fundamental Docs (Governance & Architecture)

`DLPR-Fundamental` 팀의 아키텍처 리서치, 시스템 설계안(Plans), 주요 의사결정 기록(ADR)을 보관하는 **메타·설계 문서 저장소**입니다.

> **연구 지식이나 블로그 글 작성을 찾으시나요?**  
> 실제 시뮬레이터(Isaac Sim 등) 가이드, 논문 분석, 실험 로그, 블로그 포스트는 콘텐츠 백엔드인 **[DLPR-Wiki](https://github.com/DLPR-Fundamental/DLPR-Wiki)**에 작성합니다.

## 저장소 역할 구분 (3-Repo 구조)

| 저장소 | 역할 |
| :--- | :--- |
| **`DLPR-Fundamental/docs`** *(현재 저장소)* | 팀 아키텍처 분석(`analysis/`), 설계·계약 문서(`plans/`), 의사결정 기록(`adr/`) |
| **[`DLPR-Fundamental/DLPR-Wiki`](https://github.com/DLPR-Fundamental/DLPR-Wiki)** | **Backend (Headless LLM-Wiki)** — 순수 마크다운 기반 연구 지식(`wiki/`) + 원천 메모(`raw/`) + 블로그 원문(`blog/`) |
| **`DLPR-Fundamental/DLPR-Fundamental.github.io`** *(구축 예정)* | **Frontend (GitHub Pages)** — Docusaurus v3 기반 통합 포털(`/wiki/`, `/blog/`) |

## 주요 문서

- [GitHub-Native Wiki & Blog 구축 방안 리서치](./analysis/github/2026-12_github_native_wiki_blog_research.md)
- [DLPR 지식 자산화 및 블로그 플랫폼 전체 방향성 (확정안)](./analysis/github/2026-12_dlpr_wiki_blog_direction.md)
