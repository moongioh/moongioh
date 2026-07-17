# 문기오 — 제조 웹 ERP 1인 구축·실운영 · FDE 지향

자체 소프트웨어가 없던 18인 제조·화학 중소기업에서, 요구사항 발굴부터 구축·운영까지
웹 ERP를 1인으로 설계·구축해 실운영에 안착시켰습니다 — 입사 4주 차 첫 실가동,
약 2개월에 걸쳐 발주·생산·재고·자금·관리회계 등 14개 업무 도메인으로 확장.

경력은 짧습니다. 대신 만든 것은 전부 실물로 확인하실 수 있습니다.

| 만든 것 | 요약 | 실물 |
|---|---|---|
| 🏭 **웹 ERP 풀 플로우** | 발주→생산→재고→출고→자금·관리회계 — 가용재고 네팅·최적 생산 큐를 제안하는 APS 엔진 · 실시간 발주 정합 보드 · 현장 모바일 · RBAC·감사 로그 | [워크스루: APS](https://moongioh.github.io/manufacturing-ax-portfolio/walkthroughs/워크스루-APS.html) · [시스템 오버뷰](https://moongioh.github.io/manufacturing-ax-portfolio/walkthroughs/워크스루-시스템오버뷰.html) |
| 🕸 **도메인 온톨로지** | 203개념·233엣지 지식그래프 — 적재 단계 정합성 검증(Sieve)과 AI 에이전트의 도메인 컨텍스트, 두 용도로 사용 | [워크스루: 온톨로지](https://moongioh.github.io/manufacturing-ax-portfolio/walkthroughs/워크스루-온톨로지.html) |
| 📄 **시멘틱 문서허브** | 비정형 문서 16GB → pgvector 임베딩(2,809문서·13,759청크) — RRF 하이브리드 검색 · 문장별 출처를 인용하는 AI 질의응답 · 정본 레지스트리 · 인앱 문서 등록 · RAG 초안→docx. 검색-질의응답-등록-작성 풀 플로우 | [워크스루: 문서허브](https://moongioh.github.io/manufacturing-ax-portfolio/walkthroughs/워크스루-문서허브.html) |
| 💬 **일정문의 챗봇** | 카톡 납기·일정 문의 → LLM 구조화 → 3단 판정엔진(재고→동승→신규배치) → 담당자 확인 → 카카오 알림톡 회신 | [워크스루: 챗봇](https://moongioh.github.io/manufacturing-ax-portfolio/walkthroughs/워크스루-일정문의챗봇.html) |
| 🔧 **harness-scope** | AI 코딩 에이전트의 작업 규율을 측정·점검하는 오픈소스 (Apache-2.0 · `pip install hscope` · 3-OS CI · MCP 서버) | [repo](https://github.com/moongioh/harness-scope) |

**데이터 정합 근거** — 월말 자금일보 실잔액과 분개장 누적 순증감, 두 독립 경로를 매월
교차 대조해 누계 차이가 총거래액 대비 **0.0021%**임을 확인했습니다.

**개발 방식** — 대부분을 AI 코딩 에이전트와 함께 했고, 속도의 핵심은 에이전트의 실수를
줄이는 작업 규율이었습니다(계획 승인 게이트 · pre-commit 훅 · 구현/검증 분리 리뷰 ·
온톨로지를 에이전트 컨텍스트로 공급). 이 하네스 엔지니어링을 도구로 만든 것이 harness-scope입니다.

---

📌 [포트폴리오 홈](https://moongioh.github.io/manufacturing-ax-portfolio/) ·
[이력서](https://moongioh.github.io/manufacturing-ax-portfolio/resume.html) ·
✉️ awsgioh@gmail.com
