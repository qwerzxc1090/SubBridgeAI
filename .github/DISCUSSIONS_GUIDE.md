## SubBridgeAI 처음 사용하기 · Start here

**[Windows 다운로드와 빠른 시작](https://github.com/qwerzxc1090/SubBridgeAI#readme)** · [한국어 설명서](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md) · [English guide](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md) · [업데이트 소식 / Releases](https://github.com/qwerzxc1090/SubBridgeAI/releases)

읽기와 다운로드에는 로그인이 필요 없습니다. 글을 쓰려면 GitHub에 로그인하세요. 한국어와 영어 모두 환영합니다.

**공개 글과 댓글에는 API 키, 이메일·실명, 설정 파일, 로그, 개인 경로, 실제 자막과 번역문을 넣지 마세요.** 화면을 올릴 때도 민감한 부분을 가려 주세요. 보안 문제는 [비공개 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)로 보내세요.

### 자주 묻는 질문

**Claude가 안 보여요.** [현재 다운로드](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.6)는 Gemini와 GPT를 지원하는 v0.1.0-beta.6입니다. [개발판 v0.1.0-beta.7-dev](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#개발판)의 Claude 지원은 다음 공개 업데이트에 포함할 예정입니다.

**키가 세 개 다 필요한가요?** [두 줄 저장 연습](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#키-없이-시작)은 키 없이 할 수 있습니다. AI 번역에는 활성 단계에서 쓸 공급자의 키만 필요합니다. 개발판에서는 [Anthropic 콘솔](https://platform.claude.com/keys/api-keys)에서 한 워크스페이스용 키를 발급받아 **F2 → 보안 → Claude API 키**에 등록합니다. Sonnet 5.6, Opus 5.6, Haiku 5.5 중 하나를 고르거나 **번역 단계 → 단계별 AI 모델 직접 지정**을 켜서 GPT·Gemini와 조합할 수 있습니다.

**Argon을 계속 써도 되나요?** [Google 안내](https://aistudio.google.com/docs/models/gemini-4-argon)에 따라 신규 프로젝트는 사용할 수 없고 기존 프로젝트의 요청은 [유료 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 연결됩니다. beta.6에서는 사용 전 모델과 요금을 확인하세요. 개발판은 기존 Argon 선택을 Carbon으로 한 번 이전합니다.

### 어디에 쓰면 되나요?

먼저 [FAQ](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#자주-묻는-질문)와 [게시판](https://github.com/qwerzxc1090/SubBridgeAI/discussions)에서 같은 증상이나 단축키를 검색해 보세요. 검색창의 `is:open`을 지우면 닫힌 글도 찾을 수 있습니다.

| 목적 | 글 작성 | 제목 예시 |
| --- | --- | --- |
| [질문·답변](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) | [질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) | 10번부터 마지막 자막까지 번역하려면? |
| [개선 요청](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) | [기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) | 자주 쓰는 용어를 위에 고정하고 싶어요 |
| [사용자 후기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) | [후기 작성](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) | 2단계 검수로 숫자를 비교해 봤어요 |
| [사용 팁 · General](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/general) | [팁 공유](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=general) | TXT 한 줄 안에 자막 줄바꿈 넣기 |
| [오류 신고 · Issues](https://github.com/qwerzxc1090/SubBridgeAI/issues) | [오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) | 특정 순서로 파일을 열면 창이 닫혀요 |

- **사용법을 모르겠다면** 질문·답변을 이용하세요. 해결되면 도움이 된 답변 아래 **Mark as answer**를 눌러 주세요.
- **같은 오류가 있다면** 새 신고 대신 기존 이슈에 재현 조건을 덧붙여 주세요. 오류는 Issues에, 새 기능 제안은 개선 요청에 한 번만 남기면 됩니다.
- [공지·이용 안내](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EA%B3%B5%EC%A7%80-%EC%9D%B4%EC%9A%A9-%EC%95%88%EB%82%B4)에는 운영 안내를, [릴리스](https://github.com/qwerzxc1090/SubBridgeAI/releases)에는 새 버전과 다운로드를 모읍니다. 프로그램은 미서명 무료 베타이며 AI 번역에는 본인의 API 키와 별도 요금이 필요할 수 있습니다.

### English

**Where is Claude?** The [v0.1.0-beta.6 download](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.6) supports Gemini and GPT. Claude Sonnet 5.6, Opus 5.6 and Haiku 5.5 are in [v0.1.0-beta.7-dev](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#development), planned for the next public update.

**Do I need three keys?** [Try two subtitles offline](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#work-offline) with no key. AI requires keys only for active providers. In development, create a [single-workspace key](https://platform.claude.com/keys/api-keys), use **F2 → 보안 → Claude API 키** and enable **단계별 AI 모델 직접 지정** only if you want to combine models.

**What about Argon?** [Google](https://aistudio.google.com/docs/models/gemini-4-argon) blocks new projects and routes existing requests to [paid-only Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon). Check your selection in beta.6. The development version migrates saved choices automatically.

[FAQ](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#faq) · [Search discussions](https://github.com/qwerzxc1090/SubBridgeAI/discussions) · [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Request a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) · [Share feedback](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) · [Share a tip in General](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=general)

No sign-in is needed to read or download. Sign in to post in English or Korean. Search first. If a reply solves your question, choose **Mark as answer**. For example, ask “How can I translate from subtitle 10 to the end?”

Use [Issues](https://github.com/qwerzxc1090/SubBridgeAI/issues) for reproducible bugs only. Add details to an existing report or [file a new bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml). For example, “Opening two files in this order closes the window.” Please post each request once.

**Never publish keys, personal details, settings, logs, private paths, subtitles or translations.** Use invented examples. [Report security problems privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new).

[Announcements](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EA%B3%B5%EC%A7%80-%EC%9D%B4%EC%9A%A9-%EC%95%88%EB%82%B4) cover community notices. [Releases](https://github.com/qwerzxc1090/SubBridgeAI/releases) contain downloads and updates. This unsigned beta is free. AI translation requires your own key and may incur API charges.
