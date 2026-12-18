# 팀 허브 MCP (KT CI5 삼합 3조)

Discord·Notion·GitHub·Drive를 한 주소로 **읽기만** 하는 팀 전용 MCP 서버입니다. 클라우드 작업 변경과 알림을 함께 보고, 같은 공유 자원을 AI로 보며 프로젝트를 진행합니다(결정 4 보완·결정 7).

## 연결
- 주소: `https://ktci5-discord-mcp.tole28osiers.workers.dev/mcp`
- 처음 연결 시 본인 GitHub로 로그인 → 허용. 허용 목록에 없으면 T에게 GitHub 아이디를 보내 주세요.

| AI | 설정 위치 |
|---|---|
| Gemini 앱 (팀 기본) | 설정 > 커넥터 > 수동 MCP |
| Claude | 설정 > 커넥터 > 맞춤 커넥터 추가 |
| ChatGPT | 설정 > 앱 > 고급 > 개발자 모드 > 앱 만들기 |
| Antigravity | `... > MCP Servers` 원본 설정 (`serverUrl`) |
| Cursor | `~/.cursor/mcp.json` (`url`) |
| VS Code | MCP: 서버 추가 > HTTP |

```json
{ "mcpServers": { "teamhub": { "serverUrl": "https://ktci5-discord-mcp.tole28osiers.workers.dev/mcp" } } }
```

## 도구
| 영역 | 도구 |
|---|---|
| 통합 | `team_changes` (최근 변경 묶음), `team_sources` |
| Discord | `discord_list_channels`, `discord_read_messages`, `discord_search_recent` |
| Notion | `notion_search`, `notion_read_page`, `notion_query_database` |
| GitHub | `github_list_repos`, `github_list_issues`, `github_read_issue`, `github_recent_commits`, `github_read_file` |
| Drive | `drive_search`, `drive_list_folder`, `drive_read_file` |

쓰기 도구(메시지 전송 등)는 꺼져 있습니다.

## 매일 첫 질문
```
팀 허브 MCP의 team_changes로 최근 24시간 변경을 Discord·Notion·GitHub·Drive로 나눠 요약하고, 어긋나는 것과 팀이 정할 것만 뽑아 줘.
```

## 범위와 규칙
- Discord SamHapTeam 11채널 / Notion 팀 허브 연결 페이지 / GitHub KT-SamHap 레포 / Drive `KTCI5_T3` + 팀 동기화 폴더
- 과정 제출 공유 드라이브는 보지 않습니다.
- 팀 전용입니다. 외부 공개 범위는 제출 때 정합니다.
- 토큰·비밀번호는 대화나 이슈에 붙이지 마세요.

자세한 안내: Notion "Google Drive MCP & Notion PDF 동기화 세팅 가이드" 4장.
