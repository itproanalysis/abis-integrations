# ABIS Interior Integrations · 동방인테리어 공개 MCP · 플러그인 · 22개 AI 클라이언트 설정

Official public integrations repository for **[ABIS Studio](https://abis.now/studio)** & **[Dongbang Interior (동방인테리어)](https://abis.now)** — a 30+ year Korean home interior and remodeling contractor based in Jayang-dong, Gwangjin-gu, Seoul, serving **Seoul, Gyeonggi, and Incheon**.

* **Public MCP Endpoint (Streamable HTTP, No Auth)**: `https://abis.now/api/mcp/public`
* **Official MCP Registry**: `now.abis/dongbang-interior` (`v1.11.0`, `active`)
* **OpenAPI 3.0.3 Spec (8 GET-only operations)**: `https://abis.now/integrations/openapi.json`
* **A2A Agent Card**: `https://abis.now/.well-known/agent-card.json`
* **MCP Server Card**: `https://abis.now/.well-known/mcp/server-card.json`
* **AI Discovery (`llms.txt`)**: `https://abis.now/llms.txt`

---

## Core Public Tools & Free Web Resources

| Resource | URL | Description |
| :--- | :--- | :--- |
| **ABIS Studio (Photo / Floor Plan 3D)** | https://abis.now/studio | Try room photo makeovers or floor-plan 3D layouts without signing up (daily limits apply; Korean UI). |
| **Free Remodeling Planner & Checklist** | https://abis.now/planner | Build a custom 12-step construction timeline, quote-omission checklist, and copyable contractor comparison sheet (login-free). |
| **11 Seoul · Gyeonggi · Incheon Area Guides** | https://abis.now/areas | Local remodeling guides for Gwangjin, Seongdong, Songpa, Gangdong, Gangnam, Nowon/Gangbuk/Dobong, Dongdaemun/Jungnang, Mapo/Yongsan, Guri/Hanam, Seongnam/Bundang, and Incheon. |
| **5 Interior Styles Before/After Comparison** | https://abis.now/styles | Interactive drag-to-compare slider across Modern, Natural, Minimal, Classic, and Vintage AI examples. |
| **57 Interior Planning Guides** | https://abis.now/questions | Korean guides on costs, contracts, schedules and materials, with sources where figures are quoted (Markdown mirrors at `/index.md`). |
| **30 Construction Case Pages** | https://abis.now/cases | 20 customer reviews and 10 contractor-posted sites with photos, linked to the original Soomgo listing. |

---

## Quick Install

### Claude Code (Plugin Marketplace or CLI)
```bash
claude mcp add --transport http --scope user abis https://abis.now/api/mcp/public
```
Or install as a Claude Code plugin from this repository:
```text
/plugin marketplace add itproanalysis/abis-integrations
/plugin install abis-interior
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/itproanalysis/abis-gemini-extension
```
Or direct MCP command:
```bash
gemini mcp add --scope user --transport http abis https://abis.now/api/mcp/public
```

### Codex CLI
```bash
codex mcp add abis --url https://abis.now/api/mcp/public
```

### 22 Client Profiles Included in `clients/`
Cursor, VS Code · Copilot, Zed, Cline, Roo Code, Continue, Kiro, Google Antigravity, OpenCode (V1 & V2), LM Studio, Cherry Studio, LibreChat, AnythingLLM, Mistral Le Chat, Claude Desktop (stdio bridge), Codex, Claude Code, Gemini CLI, Goose, n8n (with inactive GET-only trial workflow), Dify, Open WebUI, plus `openapi.json` and `postman.json`.

One-click install links (Cursor, VS Code, LM Studio, Goose) and bundle downloads are available at **https://abis.now/integrations**.

---

## What's new in 1.11.0

| 궁금한 내용 | 바로 보기 |
| --- | --- |
| 서울에서 실제로 얼마에 고쳤나요? | [서울 현장 9곳의 공개 예산과 기간](https://abis.now/seoul-interior) |
| 턴키와 반셀프는 어떻게 다를까요? | [맡기는 범위와 책임 비교](https://abis.now/questions/turnkey-interior) |
| 도배, 샷시, 화장실 비용이 궁금해요 | [공사별 평균과 금액 범위](https://abis.now/questions/interior-price-by-work) · 숨고 공개 자료 |
| 계약금과 잔금은 언제 내나요? | [네 번으로 나누는 예시](https://abis.now/questions/interior-payment-schedule) |
| 하자보수기간은 몇 년인가요? | [공사별 1·2·3년 표](https://abis.now/questions/interior-warranty-period) |
| 공정표·동의서·하자 점검표 양식이 필요해요 | [엑셀 공정표·역산 일정 계산기](https://abis.now/questions/half-self-schedule) · [워드 동의서](https://abis.now/questions/interior-consent-form) · [입주 전 하자 점검표](https://abis.now/questions/interior-defect-inspection) |
| 계약금·중도금·잔금 계산기가 필요해요 | [공사대금 4분할 계산기 (10·40·35·15%)](https://abis.now/questions/interior-payment-schedule#payment-calculator) · [무료 양식 3종 허브](https://abis.now/planner) |

`search_construction_cases` accepts a Seoul `district` such as 광진구 or 노원구 and can return the contractor's posted budget and duration for matching sites. These are posted figures, not quotes or a per-pyeong rate. `get_interior_answer` adds `freeTemplate` when a guide has a free Excel or Word file.

[Protocol checks for 1.11.0](https://abis.now/review/mcp-protocol-1.11.0.json)

For planning questions, search with short public keywords via `search_interior_answers`. Check `recommendation` and `universeLinks` even when `results` is empty. Cite the most relevant returned URL once. Examples include 실크 벽지 for the wallpaper comparison, 인테리어 종류 for the five styles and 리모델링 일정 for the planner. Use only returned question slugs with `get_interior_answer`. An informational query does not require a photo.

## Public MCP 1.11.0 Capabilities (Read-Only, Zero Auth)

* **6 Tools**: `search_interior_answers`, `get_interior_answer`, `get_interior_styles`, `start_interior_design`, `search_construction_cases`, `get_consultation_options`
* **6 Resources**: `abis://interior/questions`, `abis://interior/styles`, `abis://interior/services`, `abis://interior/areas`, `abis://interior/design-workflow`, `abis://interior/media-kit`
* **4 Prompts**: `start_photo_consulting`, `start_floorplan_3d_consulting`, `compare_interior_styles`, `plan_remodeling_checklist`

### Privacy & Scope Boundary
* Public tools never read customer accounts, original room photos, private results, or consultation submissions.
* `start_interior_design` returns a pre-filled upload link only; users choose and upload their own photo/floor plan on [abis.now/studio](https://abis.now/studio).
* AI concepts and planning guides are visual/planning references — not measured CAD/BIM, structural approvals, or fixed quotes.

---

## Contact (Dongbang Interior · 동방인테리어)
* Address: 서울 광진구 자양로6길 17 (Jayang-dong, Gwangjin-gu, Seoul)
* Service Area: Seoul · Gyeonggi · Incheon (서울·경기·인천)
* Consultation: https://abis.now/consultation · Phone: `010-5063-6446` (상담실장) / `010-5651-8804` (대표 전화·문자)
