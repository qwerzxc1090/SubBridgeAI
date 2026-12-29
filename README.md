# SubBridgeAI

**무료 Windows 자막 편집기** · Windows 10/11 x64 · [v0.1.0-beta.7](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7) · [English guide](guide/en.md)

원본 SRT와 번역문을 나란히 보며 편집하고 원본 타임코드에 맞춰 자막을 저장하세요. **Gemini·GPT·Claude**로 번역하고 검수할 수 있습니다.

[![포터블 ZIP 다운로드 · 설명서 포함 / Download portable ZIP](guide/images/download-zip.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip) [![실행 파일만 다운로드 / Download EXE only](guide/images/download-exe.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe)

처음이라면 [**포터블 ZIP**](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip)을 받으세요. 파일을 확인하고 **모두 압축 풀기**를 선택한 뒤 폴더 안의 EXE를 실행합니다. [EXE 한 파일](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe)로도 실행할 수 있습니다. 별도 설치나 Python, GitHub 로그인이 필요 없습니다.

미서명 베타입니다. [파일 확인과 Windows 경고 안내](guide/ko.md#파일-확인) · [이전 버전](https://github.com/qwerzxc1090/SubBridgeAI/releases) · [업데이트 내역](CHANGELOG.md)

[사용 설명서](guide/ko.md)　[FAQ](guide/ko.md#자주-묻는-질문)　[질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)　[오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml)　[기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

**새 기능 · Claude 지원**　[Claude 키 등록](guide/ko.md#claude-키-등록) → [모델 선택](guide/ko.md#어떤-모델을-고를까요) → [단계별 조합 예시](guide/ko.md#단계별-조합)

**Argon을 쓰셨다면** 기존 선택이 [유료 전용 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 바뀝니다. 번역 전 메인 모델과 F2의 번역 단계를 확인하세요. [Argon 설정 이전 안내](guide/ko.md#모델-선택)

## 빠른 시작

1. **파일 열기**로 원본 SRT를 엽니다.
2. **번역문이 있으면** 자막 하나당 한 줄로 TXT를 준비해 **번역 TXT 열기**로 불러옵니다. 직접 입력하려면 번역 칸을 더블클릭합니다.
3. **AI로 번역하려면** [본인 API 키를 등록](guide/ko.md#api-키-등록)하고 모델과 대상 언어를 고릅니다. **모두 번역**을 끄고 범위에 `1-3`을 입력한 뒤 **AI 번역**으로 먼저 시험해 보세요.
4. **F4**로 검토할 자막을 찾습니다. 모든 번역 칸을 채우고 **병합하기**(`Ctrl+S`)로 새 이름의 SRT를 저장합니다.

편집·추출·병합은 키 없이 무료입니다. AI 번역은 선택한 공급자에게 자막과 문맥을 보내며 **API 비용이 별도로 발생할 수 있습니다.** [요금과 전송 범위](guide/ko.md#비용과-개인정보)

[![Claude Sonnet 5.6을 선택한 실행 화면. 왼쪽은 순번과 시간, 중앙은 한국어 원문, 오른쪽은 러시아어 번역 예시입니다.](guide/images/dev-main.png)](guide/images/dev-main.png)

*예시용 자막과 모의 응답으로 촬영한 화면입니다. 이미지를 누르면 크게 볼 수 있습니다.*

## Claude와 1~3단계 번역

- **[Claude 모델 3개](guide/ko.md#어떤-모델을-고를까요)** · 일반 번역은 Sonnet 5.6, 전문 감수는 Opus 5.6, 빠른 초벌 번역은 Haiku 5.5로 시작해 보세요. F2 → 보안에서 [한 워크스페이스용 키](https://platform.claude.com/keys/api-keys)를 등록합니다.
- **[1~3단계 번역과 교차 검수](guide/ko.md#번역-모드)** · 기본은 한 모델로 번역과 검수를 하는 **정밀 번역 2단계**입니다. 3단계에서는 말투와 자막 길이도 다듬습니다. F2 → 번역 단계 → **단계별 AI 모델 직접 지정**을 켜면 각 단계에서 서로 다른 모델을 쓸 수 있습니다.
- **[용어집 추가 검수](guide/ko.md#용어집)** · 자막마다 해당 용어를 찾아 표기를 검사합니다. 자동 재검수를 켜면 표준·엄격 용어 확인이 필요한 자막만 마지막 모델로 최대 한 번 더 검수합니다. 기본은 꺼짐입니다.
- **[결과 비교와 복원](guide/ko.md#검토와-저장)** · 후속 검수에 실패하거나 앞서 지킨 엄격 표기가 깨지면 직전 정상 번역을 유지합니다. 자막을 우클릭하면 단계별 문장을 비교하고 원하는 결과를 적용할 수 있습니다.

공급자를 조합하면 각 공급자의 키와 전송 동의가 필요합니다. 이전 단계의 번역이 다른 공급자에게 전송될 수 있고 단계와 재검수를 추가하면 비용이 늘 수 있습니다.

## 한국어 사용 설명서

[첫 실행부터 저장까지](guide/ko.md) · [한·영 설명서 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-user-guides-ko-en.zip) · [설정과 단축키](readme.txt) · [수동 업데이트](guide/ko.md#업데이트)

[게시판 이용 안내](https://github.com/qwerzxc1090/SubBridgeAI/discussions/1) · [질문 검색](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [사용 팁](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/general) · [후기 작성](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) · [비공개 보안 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

글 작성은 GitHub 로그인이 필요합니다. 공개 글에 API 키, 설정 파일, 실제 자막이나 개인정보를 올리지 마세요.

## English user guide

[Download ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip) · [EXE only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe) · [Start here](guide/en.md) · [FAQ](guide/en.md#faq) · [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

Free portable SRT editor for Windows 10/11 x64. The interface is in Korean. See the [English walkthrough](guide/en.md) for button labels, file verification and updates. AI translation requires your own API key and may incur charges.

**New in beta.7** · [Set up Claude](guide/en.md#set-up-a-claude-key) and choose Sonnet 5.6, Opus 5.6 or Haiku 5.5. [Combine Gemini, GPT and Claude](guide/en.md#combine-models-across-stages) across up to three stages. The last model can [recheck glossary terms](guide/en.md#glossary). Each provider needs its own key and may receive earlier translations.

Saved Argon selections move to [paid-only Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon). Review model choices and costs before sending any text. [Practice offline](guide/en.md#work-offline) · [Verify your download](guide/en.md#verify-your-file) · [Release notes](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7) · [Share feedback](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0)

---

안김 소프트 · 무료 사용이 가능한 비공개 소스 프로그램입니다. GitHub의 **Source code** 압축 파일에는 공개 문서와 안내 자료만 들어 있습니다.

[Freeware License](LICENSE) · [이용약관](EULA.md) · [개인정보](PRIVACY.md) · [보안](SECURITY.md) · [외부 구성요소](THIRD_PARTY_NOTICES.md)
