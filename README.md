# SubBridgeAI · AI 자막 번역과 검수

**AI subtitle translator & SRT editor for Windows**　[English README](README.en.md) · [English guide](guide/en.md) · [한국어 설명서](guide/ko.md)

[v0.1.0-beta.9](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9) · Windows 10/11 x64 · 설치 없이 실행 · 무료 프로그램 / Portable freeware

**Gemini·GPT·Claude**로 SRT를 번역하고 용어집과 다른 이름이나 빠진 문장을 찾아 원문과 비교하세요. 검토한 번역은 원래 타임코드로 저장할 수 있습니다.

Translate, review and refine subtitles in up to three stages. Check names against your glossary, compare drafts and save the original timing.

> **AI 번역·검수에는 본인 API 키가 필요하며 별도 비용이 발생할 수 있습니다.**
>
> **AI translation and review require your own API key and may incur additional charges.**
>
> 기존 자막 편집·추출·병합은 키 없이 무료입니다. [Work offline](guide/en.md#work-offline) · [비용과 전송 범위](guide/ko.md#비용과-개인정보)

[![한국어 포터블 ZIP 다운로드](guide/images/get-ko.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip) [![Download English portable ZIP](guide/images/get-en.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip)

[한국어 EXE만 받기](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.exe) · [English EXE only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe) · [파일 확인](guide/ko.md#파일-확인) · [Verify files](guide/en.md#verify-your-file) · [이전 버전 / Releases](https://github.com/qwerzxc1090/SubBridgeAI/releases)

**처음이라면** 원하는 메뉴 언어의 ZIP 하나를 받아 **모두 압축 풀기** 후 EXE를 실행하세요. 미서명 공개 베타입니다. 앱 오른쪽 위의 **English** 링크나 [F2 → 언어 / Language](guide/ko.md#메뉴-언어)에서 언제든 언어를 바꿀 수 있습니다.

**First time?** Choose one ZIP, verify the file, select **Extract All** and run the EXE. This unsigned beta needs no installer, Python or GitHub account. [Switch the interface](guide/en.md#interface-language) without changing the subtitle language.

[사용 설명서](guide/ko.md)　[FAQ](guide/ko.md#자주-묻는-질문)　[질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)　[오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml)　[기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD)

## beta.9 업데이트

- **빈줄과 줄바꿈 복구**를 먼저 PC에서 시도합니다. 여러 자막 중 일부 응답이 잘려도 정상 번역을 보존하고 해결하지 못한 자막만 제한적으로 다시 요청합니다.
- **1~3단계 번역과 용어집 추가 검수**에서 이전 정상 결과를 보호합니다. 러시아어 이름의 격변화와 원문 문장부호를 더 세밀하게 확인합니다.
- [T 토큰 가이드](guide/ko.md#토큰-가이드)에서 현재 번역 범위와 단계별 효율을 확인하세요. 점수가 5점에 가까울수록 토큰을 적게 쓰는 예시입니다. 재시도와 추가 검수에는 비용이 들 수 있습니다.

[전체 변경 내역](CHANGELOG.md) · [빈줄과 검토 사유 확인하기](guide/ko.md#검토와-저장)

## 번역한 자막에서 검토할 줄 찾기

[![한국어 원문과 영어 번역문이 나란히 표시된 SubBridgeAI. 5번 자막을 선택하면 하단에 용어를 확인할 이유가 표시됩니다.](guide/images/dev-main.png)](guide/images/dev-main.png)

**F4**를 누르면 다음 검토 항목으로 이동합니다. 예시의 5번 자막에서는 용어집의 `battery`가 `six batteries`로 번역됐습니다. 복수형이 문맥에 맞는지 확인하세요. 하단에 검토 사유가 표시되고 **작업 내용**에서 분류별 자막 번호를 볼 수 있습니다.

*방탄소년단 콘서트에 가는 두 팬의 대화를 예시로 창작했습니다. 화면의 번역은 설명을 위해 만든 모의 응답입니다.*

## 빠른 시작

1. **파일 열기**로 원본 SRT를 열고 대상 언어를 선택합니다.
2. **F2 → 보안**에서 [Gemini](guide/ko.md#google-gemini), [OpenAI](guide/ko.md#openai), [Claude](guide/ko.md#claude-키-등록) 중 사용할 공급자의 키를 등록하고 메인 모델을 고릅니다.
3. **F3 → 용어집**에서 인물명과 그룹명을 등록합니다. 예를 들어 `방탄소년단 → BTS`를 **엄격**으로 지정하면 대소문자까지 확인합니다.
4. **모두 번역**을 끄고 범위에 `1-3`을 입력해 앞부분부터 번역합니다. 범위가 비어 있으면 전체 자막이 대상입니다. **프롬프트 미리보기**에서 전송할 내용을 먼저 확인하세요.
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

**요금과 개인정보** · 활성 용어집은 기본적으로 전체가 전송됩니다. 단계와 재검수를 추가하면 처리 시간과 API 비용이 늘 수 있습니다. 여러 공급자를 사용하면 각 공급자의 키와 전송 동의가 필요합니다. 앞선 번역과 주변 자막이 다른 공급자에게 전달될 수 있습니다. [개인정보 안내](PRIVACY.md)

**Argon을 쓰셨다면** 기존 선택이 [유료 전용 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 바뀝니다. 번역 전 메인 모델과 F2의 번역 단계를 확인하세요. [Argon 설정 이전 안내](guide/ko.md#모델-선택)

## 한국어 사용 설명서

[첫 실행부터 저장까지](guide/ko.md) · [한·영 설명서 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip) · [설정과 단축키](readme.txt) · [수동 업데이트](guide/ko.md#업데이트)

[게시판 이용 안내](https://github.com/qwerzxc1090/SubBridgeAI/discussions/1) · [질문 검색](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [사용 팁](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/general) · [후기 작성](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9B%84%EA%B8%B0) · [비공개 보안 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

글 작성은 GitHub 로그인이 필요합니다. 공개 글에 API 키, 설정 파일, 실제 자막이나 개인정보를 올리지 마세요.

## English user guide

[**English downloads & quick start**](README.en.md) · [API keys](guide/en.md#api-keys) · [Compare models](guide/en.md#choosing-a-model) · [FAQ](guide/en.md#faq) · [Version history](CHANGELOG.md)

See the [English app screenshot](guide/images/en/dev-main.png) or [compare one cue across three stages](guide/images/en/dev-compare.png). Press **F4** to move to the next flagged cue.

---

안김 소프트 · 무료 사용이 가능한 비공개 소스 프로그램입니다. GitHub의 **Source code** 압축 파일에는 공개 문서와 안내 자료만 들어 있습니다.

[Freeware License](LICENSE) · [이용약관](EULA.md) · [개인정보](PRIVACY.md) · [보안](SECURITY.md) · [외부 구성요소](THIRD_PARTY_NOTICES.md)
