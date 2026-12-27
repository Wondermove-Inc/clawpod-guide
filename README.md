# ClawPod 가이드

> 이 파일은 `docs.json`에서 자동 생성됩니다. 직접 수정하지 말고 `node scripts/generate-readme.mjs`를 실행하세요.

ClawPod의 소비자·Agent용 제품 문서입니다. 문서 작성·검증 규칙은 [DOCUMENTATION.md](./DOCUMENTATION.md)를 참고하세요.
Agent라면 작업·설명 전에 [AGENTS.md](./AGENTS.md)를 먼저 읽어 현재 runtime capability와 문서의 우선순위를 확인하세요.

[한국어 가이드](https://wondermove-inc.github.io/clawpod-guide/) · [English guide](https://wondermove-inc.github.io/clawpod-guide/en/)

## 목차

### 시작하기

- [ClawPod 시작하기](./index.mdx)
- [Portal 메뉴와 가이드 찾기](./help/portal-feature-map.mdx)
- [가입, 로그인, 계정 복구](./guides/start-account.mdx)
- [조직 초대 수락하기](./guides/accept-organization-invite.mdx)
- [ClawPod 데스크톱 앱 사용하기](./guides/use-desktop-app.mdx)
- [첫 Agent 만들기](./start/first-agent.mdx)
- [Agent란 무엇인가요?](./concepts/agent.mdx)

### 기능 안내

- [ClawPod 기능 안내](./capabilities/catalog.mdx)
- [기능 사용 조건](./capabilities/consumer-availability.mdx)
- [Browser와 웹 작업](./capabilities/browser-and-web.mdx)
- [이미지와 음성 작업](./capabilities/channels-and-media.mdx)
- [Chat과 협업](./capabilities/chat-and-collaboration.mdx)
- [연동 기능](./capabilities/integrations.mdx)
- [Skills와 도구](./capabilities/skills-and-tools.mdx)

### 대화와 업무

- [Chat Room에서 Agent와 협업하기](./guides/use-chat-room.mdx)
- [채팅 모드 선택과 맞춤 설정](./guides/use-chat-modes.mdx)
- [이전 대화 찾기](./guides/use-chat-archive.mdx)
- [파일 형식과 Agent artifact](./guides/file-formats-and-artifacts.mdx)
- [Agent에게 Browser와 CLI 작업 요청하기](./guides/use-browser-and-cli.mdx)
- [Agent Desktop과 대화 기록 보기](./guides/use-agent-desktop.mdx)
- [내 컴퓨터를 Agent에 연결하기](./guides/connect-computers.mdx)
- [Tasks에서 조직의 목표와 Agent 업무 보기](./guides/use-tasks-and-milestones.mdx)
- [회의록 만들기와 관리](./guides/use-meeting-minutes.mdx)

### Agent 만들기와 설정

- [Agent 만들기와 생성 전 검토](./guides/create-agent.mdx)
- [Agent 상태와 설정 관리하기](./guides/manage-agent.mdx)
- [스킬 찾기와 Agent 설치 관리](./guides/manage-skills.mdx)
- [AI Key와 Credential 관리](./guides/manage-credentials.mdx)
- [Claude API 연결하기](./guides/connect-claude-api.mdx)
- [Secret과 민감한 값 다루기](./guides/handle-secrets.mdx)
- [Provider와 model 선택](./guides/select-models.mdx)
- [Agent 생성 시 환경 변수 설정](./guides/configure-agent-environment.mdx)
- [SOUL.md, AGENTS.md와 Agent workspace 파일](./guides/configure-agent-workspace-files.mdx)
- [Memory와 Agent 설정](./capabilities/memory-and-configuration.mdx)
- [Agent 설정 파일 안내](./workspace-files/index.mdx)
- [SOUL.md 작성하기](./workspace-files/soul-md.mdx)
- [AGENTS.md 운영 지침](./workspace-files/agents-md.mdx)
- [TOOLS.md tool 사용 규칙](./workspace-files/tools-md.mdx)
- [MEMORY.md와 memory 폴더](./workspace-files/memory-md.mdx)
- [BOOTSTRAP.md, IDENTITY.md, USER.md, HEARTBEAT.md](./workspace-files/bootstrap-and-identity.mdx)
- [HEARTBEAT.md와 주기 점검](./guides/configure-heartbeat.mdx)

### 외부 서비스 연결

- [외부 AI 도구에서 ClawPod 사용하기](./guides/use-clawpod-mcp.mdx)
- [Resend로 이메일 보내기](./guides/use-resend-email.mdx)
- [Google Workspace 연결하고 사용하기](./guides/use-google-workspace.mdx)
- [Slack에서 Agent와 대화하기](./guides/use-slack.mdx)
- [웹사이트에 웹챗 위젯 설치하기](./guides/use-webchat.mdx)

### 이벤트 연동

- [자동화와 Webhook](./capabilities/automation-and-webhooks.mdx)
- [Webhook으로 Agent에게 이벤트 보내기](./guides/send-webhook-to-agent.mdx)

### 계정과 알림

- [계정·조직·알림 설정 관리](./guides/manage-account-and-organization.mdx)
- [계정 보안과 MFA 관리](./guides/secure-your-account.mdx)
- [알림 설정 관리](./guides/manage-notifications.mdx)

### 테넌트 관리자

- [계정과 조직 관리](./capabilities/governance-and-settings.mdx)
- [조직 만들기와 멤버·Agent 관리](./guides/manage-organization.mdx)
- [IAM, Policy, Role 관리](./guides/manage-iam.mdx)
- [Agent 가드레일 설정하기](./guides/manage-guardrails.mdx)
- [테넌트 공지 관리](./guides/manage-announcements.mdx)
- [Audit Log 확인과 내보내기](./guides/use-audit-log.mdx)
- [분석 요약과 LLM 사용 비용 확인](./guides/use-analytics.mdx)
- [대시보드와 비용 확인](./guides/use-dashboard-and-costs.mdx)
- [요금제와 구독·결제 내역 확인](./guides/manage-billing.mdx)
- [사용량과 Agent 상태 확인](./guides/check-workspace-and-system.mdx)

### 도움말

- [도움말](./help/index.mdx)

### Agent용 문서 읽기

- [Agent가 문서를 읽고 판단하는 방법](./guides/agent-document-reading.mdx)
- [Agent용 ClawPod Guide 검색 도구](./guides/use-clawpod-guide-tool.mdx)
