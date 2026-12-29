# SubBridgeAI · AI 자막 번역과 검수

[English guide](guide/en.md) · Windows 10/11 x64 · 설치 없이 실행 · [v0.1.0-beta.7](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7)

SRT 파일을 열고 **Gemini·GPT·Claude**로 번역하세요. 용어집에 등록한 이름이 다르게 번역된 줄을 찾아 원문과 비교하고, 원래 타임코드에 맞춰 새 SRT로 저장할 수 있습니다.

> **AI 번역에는 본인 API 키가 필요하며 별도 비용이 발생할 수 있습니다.**
>
> 프로그램은 무료입니다. 자막 편집·추출·병합은 키 없이 사용할 수 있습니다. [API 키 등록](guide/ko.md#api-키-등록) · [비용과 전송 범위](guide/ko.md#비용과-개인정보)
>
> **AI translation requires your own API key and may incur additional charges.** Editing and merging are free.

[![포터블 ZIP 다운로드 · 설명서 포함 / Download portable ZIP](guide/images/download-zip.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip) [![실행 파일만 다운로드 / Download EXE only](guide/images/download-exe.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe)

처음이라면 [**포터블 ZIP**](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip)을 받으세요. 파일을 확인하고 **모두 압축 풀기**를 선택한 뒤 폴더 안의 EXE를 실행합니다. [EXE 한 파일](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe)로도 실행할 수 있습니다. 별도 설치나 Python, GitHub 로그인이 필요 없습니다.

미서명 베타입니다. [파일 확인과 Windows 경고 안내](guide/ko.md#파일-확인) · [이전 버전](https://github.com/qwerzxc1090/SubBridgeAI/releases) · [업데이트 내역](CHANGELOG.md)

[사용 설명서](guide/ko.md)　[FAQ](guide/ko.md#자주-묻는-질문)　[질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)　[오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml)　[기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

## 번역한 자막에서 검토할 줄 찾기

[![한국어 원문과 영어 번역문이 나란히 표시된 SubBridgeAI. 검토할 5번과 10번 자막이 주황색으로 표시됩니다.](guide/images/dev-main.png)](guide/images/dev-main.png)

**F4**를 누르면 다음 검토 항목으로 이동합니다. 위 화면에서는 5번과 10번 자막이 검토 대상입니다. 표시된 줄은 원문과 비교한 뒤 수정 여부를 결정하세요.

*방탄소년단 콘서트에 가는 두 팬의 대화를 예시로 창작했습니다. 화면의 번역은 설명을 위해 만든 모의 응답입니다.*

## 빠른 시작

1. **파일 열기**로 원본 SRT를 열고 대상 언어를 선택합니다.
2. **F2 → 보안**에서 [Gemini](guide/ko.md#google-gemini), [OpenAI](guide/ko.md#openai), [Claude](guide/ko.md#claude-키-등록) 중 사용할 공급자의 키를 등록하고 메인 모델을 고릅니다.
3. **F3 → 용어집**에서 인물명과 그룹명을 등록합니다. 예를 들어 `방탄소년단 → BTS`를 **엄격**으로 지정하면 대소문자까지 확인합니다.
4. **모두 번역**을 끄고 범위에 `1-3`을 입력해 앞부분부터 번역합니다. **프롬프트 미리보기**에서 전송할 내용을 먼저 확인하세요.
5. **F4**로 검토하고 번역 칸을 더블클릭해 수정합니다. 모든 자막의 번역을 채운 뒤 **병합하기**(Ctrl+S)로 새 이름의 SRT를 저장하세요.

이미 번역한 TXT가 있다면 **번역 TXT 열기**로 불러와 바로 비교하세요. [자막 두 줄로 병합해 보기](guide/ko.md#키-없이-시작)

## Claude와 1~3단계 번역

| 작업 | 번역 모드 | 확인할 내용 |
| --- | --- | --- |
| 초벌 번역 | 빠른 번역 · 1단계 | 문맥을 반영한 번역 |
| 번역과 원문 대조 | 정밀 번역 · 2단계 (기본) | 오역, 누락, 숫자, 용어 |
| 자막 문장 다듬기 | 최고 품질 · 3단계 | 검수 후 말투와 자막 길이 |

기본은 메인 모델 하나로 번역과 검수를 진행합니다. [F2 → 번역 단계 → 단계별 AI 모델 직접 지정](guide/ko.md#단계별-조합)을 켜면 GPT로 번역하고 Claude로 검수한 뒤 Gemini로 문장을 다듬을 수 있습니다. [추천 모델과 전체 15개 모델](guide/ko.md#어떤-모델을-고를까요)

<details>
<summary>단계별 번역 결과 비교 및 복원 화면 보기</summary>

예시 원문은 “방탄소년단 콘서트는 처음이에요?”입니다. 자막을 우클릭하고 **단계별 번역 결과 보기**를 선택하세요. 각 문장의 바뀐 부분과 용어집 검사 결과를 확인한 뒤 원하는 문장 옆의 **적용**을 누릅니다.

![창작 대화를 바탕으로 만든 세 가지 영어 번역 예시와 BTS 표기 검사 결과](guide/images/dev-compare.png)

[결과 비교와 저장 방법](guide/ko.md#검토와-저장)

</details>

**[용어집 추가 검수](guide/ko.md#용어집)** · 기본으로 꺼져 있습니다. 켜면 표준·엄격 용어 확인이 남은 자막만 마지막 활성 모델로 최대 한 번 더 검수합니다. 후속 검수에 실패하거나 앞서 지킨 엄격 표기가 깨지면 직전 정상 번역을 유지합니다.

**요금과 개인정보** · 단계와 재검수를 추가하면 처리 시간과 API 비용이 늘 수 있습니다. 여러 공급자를 사용하면 각 공급자의 키와 전송 동의가 필요합니다. 앞선 번역과 주변 자막이 다른 공급자에게 전달될 수 있습니다. [개인정보 안내](PRIVACY.md)

**Argon을 쓰셨다면** 기존 선택이 [유료 전용 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 바뀝니다. 번역 전 메인 모델과 F2의 번역 단계를 확인하세요. [Argon 설정 이전 안내](guide/ko.md#모델-선택)

## 한국어 사용 설명서

[첫 실행부터 저장까지](guide/ko.md) · [한·영 설명서 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-user-guides-ko-en.zip) · [설정과 단축키](readme.txt) · [수동 업데이트](guide/ko.md#업데이트)

[게시판 이용 안내](https://github.com/qwerzxc1090/SubBridgeAI/discussions/1) · [질문 검색](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [사용 팁](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/general) · [후기 작성](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) · [비공개 보안 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

글 작성은 GitHub 로그인이 필요합니다. 공개 글에 API 키, 설정 파일, 실제 자막이나 개인정보를 올리지 마세요.

## English user guide

[Download ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.zip) · [EXE only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.7/SubBridgeAI-v0.1.0-beta.7-windows-x64.exe) · [Start here](guide/en.md) · [FAQ](guide/en.md#faq) · [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

SubBridgeAI is a portable **AI subtitle translator and SRT editor for Windows**. Translate with Gemini, GPT or Claude, check names against your glossary, and press **F4** to jump to flagged lines. Compare the Korean original and English translation in the [example screenshot](guide/images/dev-main.png). It shows fictional dialogue between two BTS fans and simulated translations.

The interface is in Korean. [Follow the English walkthrough](guide/en.md) for button labels. **AI translation and review require your own API key and may incur additional charges.** You can edit and merge existing subtitles for free without a key.

**New in beta.7** · [Set up Claude](guide/en.md#set-up-a-claude-key) and choose Sonnet 5.6, Opus 5.6 or Haiku 5.5. [Combine Gemini, GPT and Claude](guide/en.md#combine-models-across-stages) across up to three stages. The last model can [recheck glossary terms](guide/en.md#glossary). Each provider needs its own key and may receive earlier translations.

Saved Argon selections move to [paid-only Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon). Review model choices and costs before sending any text. [Practice offline](guide/en.md#work-offline) · [Verify your download](guide/en.md#verify-your-file) · [Release notes](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7) · [Share feedback](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0)

---

안김 소프트 · 무료 사용이 가능한 비공개 소스 프로그램입니다. GitHub의 **Source code** 압축 파일에는 공개 문서와 안내 자료만 들어 있습니다.

[Freeware License](LICENSE) · [이용약관](EULA.md) · [개인정보](PRIVACY.md) · [보안](SECURITY.md) · [외부 구성요소](THIRD_PARTY_NOTICES.md)
