# ABIS connector bundle 1.11.0

MCP 1.11.0 · 22 client profiles · checked 2026-12-19

Public MCP: https://abis.now/api/mcp/public

## Cursor

File: cursor.mcp.json

1. 간편 설치를 누르고 Cursor의 추가 화면에서 확인하세요.
2. 또는 ~/.cursor/mcp.json의 mcpServers에 abis 항목을 합치세요.

Source: https://prod.cursor.com/docs/mcp/install-links

## VS Code · Copilot

File: vscode.mcp.json

1. 간편 설치를 누르고 VS Code의 MCP 추가 확인 화면에서 승인하세요.
2. 또는 명령 팔레트에서 MCP: Open User Configuration을 열어 servers에 abis를 합치세요.

Source: https://code.visualstudio.com/docs/agents/reference/mcp-configuration

## Zed

File: zed.json

1. Zed 설정 파일(~/.config/zed/settings.json)의 context_servers에 abis를 합치세요.
2. 또는 Settings → AI → MCP Servers에서 Add Remote Server로 공통 MCP 주소를 입력하세요.

Source: https://zed.dev/docs/ai/mcp

## Cline

File: cline.mcp.json

1. MCP Servers → Configure에서 설정 파일을 여세요.
2. mcpServers의 abis를 합치세요. Streamable HTTP를 사용합니다.

Source: https://docs.cline.bot/mcp/mcp-overview

## Roo Code

File: roo.mcp.json

1. MCP → Edit Global MCP를 여세요.
2. mcpServers에 abis를 합치세요. 자동 승인 설정은 바꾸지 않습니다.

Source: https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/

## Continue

File: continue.yaml

1. 프로젝트의 .continue/mcpServers/abis.yaml로 저장하세요.
2. Continue Agent 모드에서 abis 도구를 활성화하세요.

Source: https://docs.continue.dev/customize/deep-dives/mcp

## Kiro

File: kiro.mcp.json

1. ~/.kiro/settings/mcp.json의 mcpServers에 abis를 합치세요.
2. 설치 버전의 MCP 설정에서 연결 상태를 확인하세요.

Source: https://kiro.dev/docs/mcp/configuration/

## Google Antigravity

File: antigravity.mcp.json

1. MCP Servers → Manage MCP Servers → View raw config를 여세요.
2. mcpServers에 abis를 합치세요. 현재 문서의 전역 경로는 ~/.gemini/config/mcp_config.json입니다.

Source: https://antigravity.google/docs/mcp

## OpenCode V2

File: opencode-v2.json

1. OpenCode V2의 opencode.json에서 mcp.servers에 abis를 합치세요.
2. V1은 별도 opencode-v1.json을 사용하세요. 두 버전의 구조가 다릅니다.

Source: https://opencode.ai/v2/docs/mcp-servers

## LM Studio

File: lmstudio.mcp.json

1. 간편 설치를 누르고 LM Studio에서 추가를 확인하세요.
2. 도구 호출을 지원하는 모델과 함께 사용하세요.

MCP 호스트 지원 버전과 도구 호출 가능한 모델

Source: https://lmstudio.ai/docs/app/mcp/deeplink

## Cherry Studio

File: cherry.mcp.json

1. 설정 → MCP → 서버 추가에서 JSON을 가져오세요.
2. 연결 방식을 Streamable HTTP로 확인하고 사용할 Agent에 abis를 연결하세요.

Source: https://docs.cherryai.com.cn/advanced-basic/extensions/mcp

## LibreChat

File: librechat.yaml

1. 관리하는 librechat.yaml의 mcpServers에 abis를 합치세요.
2. 설정을 반영한 뒤 대화의 도구 메뉴나 Agent에서 abis를 선택하세요.

LibreChat 인스턴스 설정 권한

Source: https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers

## AnythingLLM

File: anythingllm.mcp.json

1. Agent Skills의 MCP 설정에서 설정 파일을 여세요.
2. mcpServers에 abis를 합치세요. AnythingLLM의 Streamable HTTP 형식은 type: streamable입니다.

Source: https://docs.anythingllm.com/mcp-compatibility/overview

## Mistral Le Chat

File: mistral-guide.md

1. Le Chat 또는 Mistral Studio의 Connectors에서 Custom MCP Connector를 추가하세요.
2. URL은 https://abis.now/api/mcp/public, 인증은 None(공개 읽기 전용)으로 선택하세요.
3. 공개 도구 6개를 활성화하고 대화에서 ABIS 도구 사용을 허용하세요.

Custom MCP Connector를 지원하는 Mistral 계정·워크스페이스

Source: https://docs.mistral.ai/studio/connectors/overview

## Claude Desktop · stdio 호환

File: stdio.mcp.json

1. 원격 서버 직접 연결을 지원하면 공통 MCP 주소를 먼저 사용하세요.
2. stdio만 지원하는 버전은 Developer → Edit Config에 이 설정을 합친 뒤 앱을 다시 여세요.
3. Windows에서 npx를 찾지 못하면 command를 설치된 npx.cmd의 절대 경로로 지정하세요.

Node.js와 npx. 고정 버전 mcp-remote가 로컬 프로세스로 실행됩니다.

Source: https://github.com/punkpeye/mcp-remote

## Codex

File: codex.toml

1. 연결 명령을 실행하거나 ~/.codex/config.toml에 abis 항목을 합치세요.
2. 새 세션 또는 MCP 설정의 다시 시작 후 공개 도구를 확인하세요.

Command: `codex mcp add abis --url https://abis.now/api/mcp/public`

Source: https://learn.chatgpt.com/docs/extend/mcp

## Claude Code

File: claude-code.mcp.json

1. 연결 명령을 실행하거나 프로젝트 .mcp.json에 abis를 합치세요.
2. MCP 메뉴에서 연결 상태를 확인하세요.

Command: `claude mcp add --transport http --scope user abis https://abis.now/api/mcp/public`

Source: https://code.claude.com/docs/en/mcp

## Gemini CLI

File: gemini-cli.settings.json

1. 연결 명령을 실행하거나 ~/.gemini/settings.json의 mcpServers에 abis를 합치세요.
2. Gemini 앱 계정 연결과 CLI 설정은 별도입니다.

Command: `gemini mcp add --scope user --transport http abis https://abis.now/api/mcp/public`

Source: https://geminicli.com/docs/tools/mcp-server/

## Goose

File: goose.yaml

1. 간편 설치를 누르거나 goose configure → Add Extension → Remote (Streamable HTTP)를 선택하세요.
2. 또는 ~/.config/goose/config.yaml의 extensions에 abis 항목을 합치세요.

Source: https://goose-docs.ai/docs/getting-started/using-extensions/

## n8n

File: n8n-guide.md

1. AI Agent에 MCP Client Tool을 연결하고 Streamable HTTP를 선택하세요.
2. 주소는 https://abis.now/api/mcp/public, 인증은 None, 도구는 공개 6개입니다.
3. 간단히 시험하려면 함께 제공하는 n8n-workflow.json을 가져와 수동 실행하세요. 공개 컨설팅 준비 링크만 조회합니다.

Streamable HTTP를 지원하는 n8n 버전·워크스페이스 권한. AI Agent 사용 시 별도 모델 설정

Source: https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp/

## Dify

File: dify-guide.md

1. Integrations → Tools → MCP에서 서버를 추가하세요.
2. URL은 https://abis.now/api/mcp/public, 식별자는 abis로 정하세요. ABIS 인증은 필요하지 않습니다.
3. 도구 6개를 가져와 Agent에 추가하세요. Swagger API에는 함께 제공한 OpenAPI 주소를 가져올 수도 있습니다.

Dify 워크스페이스 도구 관리 권한

Source: https://docs.dify.ai/en/cloud/use-dify/workspace/tools

## Open WebUI

File: openwebui-guide.md

1. 관리자 설정 → Integrations → External Tool Servers에서 연결을 추가하세요.
2. Type은 MCP (Streamable HTTP), URL은 https://abis.now/api/mcp/public, ABIS 인증은 없음으로 선택하세요.
3. Verify에서 도구를 확인하고 사용할 사용자·그룹에 허용하세요. OpenAPI로 연결할 때는 MCP JSON 대신 OpenAPI 주소를 사용하세요.

v0.6.31 이상 및 인스턴스 관리자 권한

Source: https://docs.openwebui.com/features/extensibility/mcp/

## Shared scope

Merge only the abis entry; preserve existing servers, credentials and approval preferences. No ABIS credentials are required. The stdio profile launches the pinned mcp-remote package locally and requires Node.js/npx; prefer native HTTP where available.

Six public read-only tools provide answers, cited construction cases, catalog choices, design entry and consultation links. For planning queries check recommendation.url and universeLinks from search_interior_answers, including when no question slug matches. Cite one relevant link. For a pair of named styles link comparison.url. For a matched feature use photoReference.url with its fragment. For visual requests use start_interior_design and show action.url. Photo upload and paid image generation are user-initiated on https://abis.now/studio. Do not send raw conversation, photo URLs, phone numbers or account data through public tool inputs. An importable configuration is not proof of a user's account activation or directory approval.

## Generic REST clients

Import openapi.json into compatible tools, or postman.json into Postman. n8n-workflow.json is inactive by default and reads a public preparation guide only. It does not call a paid model, generate an image, contact a customer or submit a consultation. Adjust the room/needs catalog values in its HTTP Request node.

## OpenCode versions

V2 uses mcp.servers (opencode-v2.json). V1 uses mcp directly (opencode-v1.json). Choose the format matching your installed version.
