# SubBridgeAI

**무료 Windows 자막 편집기** · Windows 10/11 x64 · [v0.1.0-beta.6](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.6) · [English guide](guide/en.md)

원본 SRT와 번역문을 나란히 보고 수정한 뒤, 원본 타임코드에 맞춰 새 자막을 저장하세요. **설치나 GitHub 로그인 없이** 사용할 수 있습니다.

[![포터블 ZIP 다운로드 · 설명서 포함 / Download portable ZIP](guide/images/download-zip.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.zip) [![실행 파일만 다운로드 / Download EXE only](guide/images/download-exe.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.exe)

처음이라면 [**포터블 ZIP**](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.zip)을 권장합니다. 파일을 확인하고 **모두 압축 풀기**를 선택한 뒤 EXE를 실행하세요. 설명서가 필요 없다면 [EXE 한 파일](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.exe)로 충분합니다. Python은 필요 없습니다.

미서명 베타입니다. [파일 확인과 Windows 경고 안내](guide/ko.md#파일-확인) · [이전 버전](https://github.com/qwerzxc1090/SubBridgeAI/releases) · [업데이트 내역](CHANGELOG.md)

[사용 설명서](guide/ko.md)　[FAQ](guide/ko.md#자주-묻는-질문)　[질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)　[오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml)　[기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

**현재 공개 EXE는 Gemini와 GPT를 지원합니다.** Claude 설정이 보이지 않는 것은 정상입니다. [다음 업데이트 미리보기](guide/ko.md#개발판)에서 Claude 모델 3개와 Gemini 4 Argon 설정의 유료 Carbon 이전을 확인하세요.

## 빠른 시작

1. **파일 열기**로 원본 SRT를 엽니다.
2. **번역문이 있으면** 자막 하나당 한 줄로 TXT를 준비해 **번역 TXT 열기**로 불러옵니다. 직접 입력하려면 번역 칸을 더블클릭합니다.
3. **대신 AI를 쓰려면** [본인 API 키를 등록](guide/ko.md#api-키-등록)하고 모델과 대상 언어를 고릅니다. **모두 번역**을 끄고 범위에 `1-3`을 입력한 뒤 **AI 번역**으로 먼저 시험해 보세요.
4. **F4**로 검토할 자막을 찾습니다. 모든 번역 칸을 채우고 **병합하기**(`Ctrl+S`)로 새 이름의 SRT를 저장합니다.

편집·추출·병합은 키 없이 무료입니다. AI 번역은 선택한 공급자에게 자막과 문맥을 보내며 **API 비용이 별도로 발생할 수 있습니다.** [요금과 전송 범위](guide/ko.md#비용과-개인정보)

[![실행 화면. 왼쪽은 순번과 시간, 중앙은 한국어 원문, 오른쪽은 러시아어 번역 예시입니다.](guide/images/main.png)](guide/images/main.png)

*예시용 자막과 모의 응답으로 촬영한 화면입니다. 이미지를 누르면 크게 볼 수 있습니다.*

## v0.1.0-beta.6에서 달라진 점

- **[1~3단계 번역](guide/ko.md#번역-모드)** · 번역만 하거나, 정확성 검수와 자막 감수까지 진행할 수 있습니다. 기본은 **정밀 번역 2단계**입니다.
- **[용어집 추가 검수](guide/ko.md#용어집)** · 자막별로 용어를 찾고 번역 결과를 검사합니다. 선택하면 미해결 표준·엄격 용어가 있는 자막만 최대 한 번 더 검수합니다.
- **[결과 비교와 복원](guide/ko.md#검토와-저장)** · 자막을 우클릭하면 각 단계의 결과를 비교하고 원하는 문장으로 되돌릴 수 있습니다.

<details>
<summary>다음 공개 업데이트 예정 · v0.1.0-beta.7-dev 개발판</summary>

- **Claude Sonnet 5.6**으로 일반 번역, **Claude Opus 5.6**으로 전문 감수, **Claude Haiku 5.5**로 빠른 초벌 작업을 할 수 있습니다.
- [Claude 키 발급](https://platform.claude.com/keys/api-keys) 후 개발판의 **F2 → 보안 → Claude API 키**에 등록합니다. [단계별 모델 직접 지정](guide/ko.md#개발판)을 켜면 Gemini·GPT·Claude를 함께 쓸 수 있습니다.
- Google의 [Argon 정책](https://aistudio.google.com/docs/models/gemini-4-argon)에 따라 새 프로젝트는 Argon을 호출할 수 없고 기존 요청은 [유료 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 연결됩니다. 개발판은 저장된 Argon 선택을 자동으로 바꿉니다.

이 기능들은 아직 다운로드할 수 없습니다. [키 없이 자막 두 줄로 연습](guide/ko.md#키-없이-시작)은 현재 공개판에서도 가능합니다.

</details>

## 한국어 사용 설명서

[첫 실행부터 저장까지](guide/ko.md) · [한·영 설명서 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-user-guides-ko-en.zip) · [설정과 단축키](readme.txt) · [수동 업데이트](guide/ko.md#업데이트)

[게시판 이용 안내](https://github.com/qwerzxc1090/SubBridgeAI/discussions/1) · [질문 검색](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [사용 팁](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/general) · [후기 작성](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) · [비공개 보안 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

글 작성은 GitHub 로그인이 필요합니다. 공개 글에 API 키, 설정 파일, 실제 자막이나 개인정보를 올리지 마세요.

## English user guide

[Download ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.zip) · [EXE only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.exe) · [Start here](guide/en.md) · [FAQ](guide/en.md#faq) · [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

Free portable SRT editor for Windows 10/11 x64. The interface is in Korean. See the [English walkthrough](guide/en.md) for button labels, file verification and updates. AI translation requires your own API key and may incur charges.

**The beta.6 download supports Gemini and GPT.** See the [unreleased development guide](guide/en.md#development) for Claude Sonnet 5.6, Opus 5.6 and Haiku 5.5, key setup, mixed stages and migration from Argon to paid-only Carbon. [Practice without a key](guide/en.md#work-offline).

---

안김 소프트 · 무료 사용이 가능한 비공개 소스 프로그램입니다. GitHub의 **Source code** 압축 파일에는 공개 문서와 안내 자료만 들어 있습니다.

[Freeware License](LICENSE) · [이용약관](EULA.md) · [개인정보](PRIVACY.md) · [보안](SECURITY.md) · [외부 구성요소](THIRD_PARTY_NOTICES.md)
