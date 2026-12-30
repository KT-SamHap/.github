# 팀 허브 MCP (KT CI5 삼합 3조)

**OpenProject를 기준으로** Notion·GitHub·Drive·Discord를 한 주소에서 통합하는 팀 전용 MCP 서버입니다(OpenProject·Notion·GitHub·Drive는 읽기 전용, Discord는 쓰기 포함). 일정·이슈·확정 기준의 원본은 OpenProject이고, 값이 다르면 OpenProject 값을 씁니다(결정 95).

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

## 도구 (현재 활성 27개 · v0.9 기준)
| 영역 | 상태 | 도구 |
|---|---|---|
| 기준값 (먼저) | 활성 (읽기) | `get_baseline`, `get_changes_since` |
| OpenProject (기준) | 활성 (읽기) | `openproject_status`, `openproject_schedule`, `openproject_read_work_package`, `openproject_wiki_map` |
| 통합 | 활성 (읽기) | `ai_pm_briefing` (스탠드업), `team_changes` (최근 변경 묶음), `team_sources` |
| Discord (읽기) | 활성 (읽기) | `discord_list_channels`, `discord_read_messages`, `discord_search_recent` |
| Discord (쓰기) | 활성 (쓰기) | `discord_send_message`, `discord_add_reaction`, `discord_create_thread` |
| Notion | 활성 (읽기) | `notion_search`, `notion_read_page`, `notion_query_database` |
| GitHub | 활성 (읽기) | `github_list_repos`, `github_list_issues`, `github_read_issue`, `github_search_issues`, `github_recent_commits`, `github_read_file` |
| Drive | 활성 (읽기) | `drive_search`, `drive_list_folder`, `drive_read_file` |
| KT Cloud D1 | 미연결 | 현재 시크릿 미등록으로 비활성 (연결 시 `ktcloud_status` 등 조회 도구 8개 활성화) |

- 현재 `WRITE_ENABLED=true`로 **Discord 쓰기 도구 3개**가 켜져 있습니다. 공지·메시지 전송 시 `[일반공지]`/`[자동공지]` 머릿말 규칙을 지키고, OpenProject·Notion·GitHub·Drive는 읽기 전용입니다.

## 매일 첫 질문
```
팀 허브 MCP의 ai_pm_briefing과 team_changes로 최근 24시간 변경을 요약하고, OpenProject 일정과 어긋나는 것과 팀이 정할 것만 뽑아 줘.
```

## 코드와 작업 연결
- GitHub PR **본문**에 `OP#<작업번호>`를 적습니다. 제목이나 커밋 메시지만으로는 연결되지 않습니다.

## 범위와 규칙
- OpenProject 실무통합 프로젝트 / Notion 팀 허브 연결 페이지 / GitHub KT-SamHap 레포 / Drive `KTCI5_T3` + 팀 동기화 폴더 / Discord SamHapTeam 10채널
- 과정 제출 공유 드라이브는 보지 않습니다.
- 팀 전용입니다. 외부 공개 범위는 제출 때 정합니다.
- 토큰·비밀번호·서버 공인 IP는 대화나 공개 저장소에 붙이지 마세요.

자세한 안내: OpenProject Wiki `I. Gemini MCP 대화형 팀 협업 가이드`.
