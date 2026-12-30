# SubBridgeAI 사용 설명서

[처음으로](../README.md) · [English](en.md) · **v0.1.0-beta.9** · 2026-12-30

[다운로드](#다운로드) · [키 없이 시작](#키-없이-시작) · [API 키 등록](#api-키-등록) · [모델 선택](#모델-선택) · [번역 모드](#번역-모드) · [용어집](#용어집) · [검토와 저장](#검토와-저장) · [비용](#비용과-개인정보) · [FAQ](#자주-묻는-질문)

[메뉴 언어 변경](#메뉴-언어) · [Claude 키 등록](#claude-키-등록) · [모델 15개 비교](#어떤-모델을-고를까요) · [단계별 조합](#단계별-조합) · [업데이트](#업데이트)

## 다운로드

**AI 번역에는 본인 API 키가 필요하며 별도 비용이 발생할 수 있습니다.** 기존 자막의 편집·추출·병합에는 키가 필요 없습니다.

SubBridgeAI는 Windows 10/11 x64에서 설치 없이 쓰는 [무료 자막 편집기](../LICENSE)입니다. 한국어와 영어를 지원하며 GitHub 계정과 Python은 필요 없습니다. **아래 파일 중 하나만 선택하세요.**

| 선택 | 받은 뒤 할 일 |
| --- | --- |
| [포터블 ZIP · 추천](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip) | 마우스 오른쪽 버튼 → **모두 압축 풀기** → 폴더 안 EXE 실행. 한·영 설명서, 라이선스, 개인정보·보안·외부 구성요소 안내 포함 |
| [EXE만 받기](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.exe) | 원하는 폴더에 저장하고 파일 확인 후 더블클릭 |
| [한·영 설명서만 받기](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip) | ZIP을 풀고 `readme.txt` 또는 `readme_en.txt` 열기. 실행 파일은 미포함 |

[릴리스 페이지](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9)에서 직접 받을 때는 **Assets**를 펼치세요. `.sha256`은 대조용 텍스트이며, GitHub가 자동으로 붙이는 **Source code**에는 안내 자료만 들어 있습니다. **Code → Download ZIP**도 프로그램 다운로드용이 아닙니다.

### 메뉴 언어

위의 ZIP과 EXE는 한국어로 시작합니다. 영어로 시작하려면 [English ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) 또는 [English EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe)를 받으세요. 두 배포본은 기능이 같습니다.

1. 오른쪽 위 **English** 또는 **한국어**를 누릅니다. **F2 → 언어 / Language**에서도 열 수 있습니다.
2. **한국어**, **English**, **Windows 언어 사용** 중 하나를 고릅니다. **Windows 언어 사용**을 선택하면 Windows 표시 언어가 한국어일 때 한국어로, 그 외에는 영어로 시작합니다.
3. **확인**을 누르면 편집 중인 자막과 검색어를 유지한 채 메뉴가 바뀝니다. **취소**하면 기존 언어가 유지됩니다.

**번역 대상**은 AI 모델 옆에서 별도로 선택합니다. 배포본별로 메뉴 언어를 기억하며 같은 Windows 사용자의 모델, 용어집과 키 보관 설정은 공유합니다. 두 배포본을 동시에 실행하지 마세요. Windows가 표시하는 예·아니요 버튼과 파일 대화상자는 시스템 언어를 따를 수 있습니다. 프롬프트 미리보기에는 실제로 전송할 지시문이 표시되므로 영어판에서도 한국어가 보일 수 있습니다.

![언어 설정에서 한국어·영어·Windows 언어 선택](images/language.png)

### 파일 확인

1. 받은 파일에 맞는 체크섬을 엽니다. [포터블 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip.sha256) · [EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.exe.sha256) · [설명서 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip.sha256)
2. 다운로드 폴더에서 PowerShell을 열고 받은 파일에 맞는 명령 **한 줄만** 실행하세요. 파일명이 바뀌었다면 실제 이름을 넣습니다.

```powershell
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-windows-x64.zip" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-windows-x64.exe" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip" -Algorithm SHA256
```

3. 결과의 **Hash**와 체크섬 파일 앞의 64자 전체를 비교합니다. 다르면 실행하지 말고 공식 페이지에서 다시 받으세요. ZIP은 압축을 풀기 전에 비교합니다.

이 베타에는 코드 서명이 없습니다. Windows에서 게시자를 알 수 없거나 앱의 평판 정보가 부족하다는 경고가 나올 수 있습니다. 일치하는 해시는 배포 파일과 같은지 확인하는 데 쓰이며, 게시자 신원이나 안전성을 보증하지 않습니다. 보안 기능을 끄지 마세요. 출처가 불확실하거나 악성 코드가 탐지되면 실행을 중지하고 [비공개로 알려 주세요](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new).

[Microsoft SmartScreen 안내](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Get-FileHash 설명](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## 키 없이 시작

처음 실행하면 이용약관을 읽고 동의할 경우 진행합니다. SRT는 시작·종료 시간이 있는 자막 파일입니다. **파일 열기**로 원본 `.srt`를 선택하세요. 원본이 TXT이면 타임코드가 없습니다.

- **직접 번역**하려면 오른쪽 번역 칸을 더블클릭하고 입력한 뒤 Enter를 누릅니다. Esc로 입력을 취소합니다.
- **외부 번역**을 쓰려면 **추출하기**로 원문을 TXT로 저장합니다. 번역한 TXT를 **번역 TXT 열기**로 불러옵니다. 원본 자막 하나당 TXT 한 줄을 유지하세요. 자막 안에서 줄을 바꾸려면 같은 줄에 `<br/>`를 넣으세요.
- [검토와 저장](#검토와-저장)으로 이동합니다. AI 번역 버튼을 누를 필요가 없습니다.

<details>
<summary>연습용 자막 두 개로 병합해 보기</summary>

방탄소년단 콘서트에 가는 두 팬의 대화를 예시로 창작했습니다. 실제 인터뷰나 가사를 인용하지 않았습니다.

메모장에 아래 내용을 넣고 UTF-8로 `sample.srt`를 저장하세요. 파일 형식은 **모든 파일**로 지정합니다.

```text
1
00:00:01,000 --> 00:00:03,000
방탄소년단 콘서트는 처음이에요?

2
00:00:04,000 --> 00:00:06,000
네. 어젯밤부터 짐을 쌌어요.
```

아래 두 줄은 UTF-8로 `sample.txt`에 저장합니다.

```text
Is this your first BTS concert?
Yes. I started packing last night.
```

**파일 열기**에서 SRT, **번역 TXT 열기**에서 TXT를 선택합니다. 두 행이 맞으면 Ctrl+S로 `sample-en.srt`를 저장하세요. 원래 시간에 영어 두 문장이 들어갑니다.

</details>

![공개판 메인 화면. 왼쪽은 타임코드, 가운데는 한국어 원문, 오른쪽은 영어 번역 예시입니다.](images/main.png)

*두 팬의 대화는 창작 예시이며 AI 응답은 모의 데이터입니다. 번역 결과와 처리 속도는 실제 API 성능을 나타내지 않습니다.*

## API 키 등록

**AI 번역을 쓸 때만** 필요합니다. 처음에는 사용할 공급자 하나만 선택하세요. 키는 비밀번호처럼 관리하고 게시판·채팅·스크린샷에 넣지 마세요.

### Google Gemini

1. [Google AI Studio 키 관리](https://aistudio.google.com/api-keys)에 로그인합니다. 안내에 따라 약관과 사용 가능 지역을 확인합니다.
2. **Create API key**를 누르고 사용할 프로젝트를 선택하거나 새로 만듭니다. 기존 프로젝트가 보이지 않으면 **Projects**에서 가져오기와 권한을 확인합니다.
3. 발급한 키를 복사하고 앱의 **F2 → 보안 → Gemini API 키**에 붙여넣습니다. [Google 키 발급 안내](https://aistudio.google.com/docs/api-key)

### OpenAI

1. [OpenAI Platform 키 관리](https://platform.openai.com/api-keys)에 로그인하고 사용할 조직과 프로젝트를 확인합니다.
2. **Create new secret key**를 선택해 키를 만들고 생성 화면에서 복사합니다. 전체 비밀 키는 다시 볼 수 없습니다.
3. 앱의 **F2 → 보안 → ChatGPT API 키**에 붙여넣습니다. 이 칸에는 OpenAI API 키를 입력합니다. [OpenAI 키 관리 안내](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key)

### Claude 키 등록

1. [Anthropic 콘솔](https://platform.claude.com/keys/api-keys)에 로그인합니다. **F2 → 보안 → Claude API 키 → 키 발급**에서도 열 수 있습니다.
2. **Create key**를 누릅니다. 연결 방법을 물으면 **Somewhere else**를 고릅니다. 키 이름과 만료일을 정하고 **Linked account**에서 본인(you)을 선택하세요.
3. **Scope**에서 사용할 워크스페이스 **한 곳**을 고릅니다. 이 앱은 조직 전체 범위 키를 지원하지 않습니다. 버튼이 비활성화되어 있으면 관리자에게 권한을 확인하세요. [키 발급 안내](https://platform.claude.com/docs/en/get-api-key)
4. 전체 키는 처음 한 번만 보입니다. **Claude API 키** 칸에 붙여넣고 **키 유지**를 정한 뒤 **확인**을 누릅니다. 화면을 공유할 때는 **숨기기**를 사용하세요.
5. [사용량](https://platform.claude.com/spending/api-usage)과 [결제·크레딧](https://platform.claude.com/spending/billing), [모델별 요금](https://platform.claude.com/docs/en/about-claude/pricing)을 확인하세요. API 이용에는 비용이 들 수 있습니다. 각 공급자에게 처음 보낼 때 전송 범위를 읽고 동의한 경우에만 계속하세요.

<details>
<summary>F2 보안 화면과 세 공급자 입력 칸 보기</summary>

![F2 보안 탭에 비어 있는 세 API 키 입력 칸과 키 유지, 발급, 삭제 버튼이 있습니다.](images/dev-security.png)

</details>

### 저장과 삭제

세 공급자의 키를 따로 관리합니다. **키 유지**에서 처음에는 **이번 실행 동안만**을 선택하고 **확인**을 누르세요. **1회 사용 후 삭제**는 한 작업의 여러 단계와 재시도를 마친 뒤 키를 지웁니다. **시간제한**은 번역 중 만료되면 작업이 끝날 때까지 삭제를 미룹니다. **이 PC에 암호화 저장**은 Windows DPAPI로 암호화해 현재 계정에 저장합니다.

삭제하려면 F2 → 보안에서 공급자별 또는 **모든 API 키 삭제**를 선택하고 설정 창에서 **확인**을 누르세요. 유출된 경우에는 공급자 페이지에서도 즉시 폐기하고 새 키로 바꾸세요.

## 모델 선택

1. **파일 열기**로 원본 SRT를 먼저 불러옵니다. **AI 모델**과 오른쪽 대상 언어를 선택합니다. **추출하기** 옆 언어는 TXT 파일명에 쓰입니다.
2. **모델 노출 → 추천**에서 계정에 허용된 모델을 선택합니다. 처음에는 단계별 모델 지정을 끄고 한 모델로 시작하세요.
3. 다른 모델은 **전체** 또는 **사용자 정의**에서 고릅니다. **F2 → 모델**에서도 목록을 편집할 수 있습니다.

### 어떤 모델을 고를까요?

기본은 **Gemini 4 Hydrogen**입니다. 기존 사용자는 아래 Argon 변경을 제외하고 저장한 메인 모델을 유지합니다. **F2 → 모델**에서 추천 9개, 전체 15개 또는 사용자 정의를 선택하세요.

| 공급자 | 추천 3개씩 | 전체에서 추가로 선택 |
| --- | --- | --- |
| Gemini | Gemini 4 Hydrogen, Gemini 4 Neon, Gemini 3.5 Flash-Lite | Gemini 4 Carbon, Gemini 3.8 Flash, Gemini 3.1 Pro Preview |
| OpenAI | GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Sol |
| Anthropic | Claude Sonnet 5.6, Claude Opus 5.6, Claude Haiku 5.5 | 없음 |

- **Claude Sonnet 5.6** (`claude-sonnet-5-6`) · 일상 대화와 정확성 검수에 먼저 써 보세요.
- **Claude Opus 5.6** (`claude-opus-5-6`) · 전문 용어나 말투를 세밀하게 감수할 때 적합합니다.
- **Claude Haiku 5.5** (`claude-haiku-5-5`) · 초벌 번역이나 분량이 많은 작업에 권장합니다.

앱은 세 Claude 모델의 추론 노력을 낮음(`low`)으로 설정합니다. 언어 옆 **?** 위에 마우스를 올려 도움말을 확인하세요. 실제 이용 가능 여부는 계정과 워크스페이스에 따라 다릅니다. [Anthropic 모델 목록](https://platform.claude.com/docs/en/models/overview)

**Gemini 4 Argon을 쓰던 경우** · [Google의 정책](https://aistudio.google.com/docs/models/gemini-4-argon)에 따라 2026년 12월 15일부터 신규 프로젝트는 Argon을 호출할 수 없으며 기존 프로젝트의 요청은 Carbon으로 연결됩니다. [Carbon은 무료 등급이 없고 추론 토큰도 과금됩니다.](https://aistudio.google.com/docs/pricing#gemini-4-carbon) [지원 변경 안내](https://aistudio.google.com/docs/deprecations)

beta.7부터 메인·사용자 정의·단계별 모델에 남은 `gemini-4-argon`을 `gemini-4-carbon`으로 바꿉니다. 중복된 선택을 정리하고 해당 사용자에게 한 번 안내합니다. 과거 번역 이력과 통계는 그대로 둡니다. **번역 전에 각 단계의 실제 사용 모델과 요금을 확인하세요.**

<details>
<summary>Claude를 선택한 메인 화면과 F2 모델 목록 보기</summary>

![Claude Sonnet 5.6이 선택된 메인 화면과 예시 자막](images/dev-main.png)

![F2 모델 탭에서 추천 목록을 선택한 화면. 공급자별로 모델 3개씩 선택되어 있습니다.](images/dev-models.png)

</details>

## 번역 모드

| 선택 | 작업 내용 |
| --- | --- |
| 빠른 번역 · 1단계 | 원문과 앞뒤 문맥으로 번역합니다. |
| 정밀 번역 · 2단계 **기본** | 번역한 뒤 원문과 비교해 의미·누락·숫자·문법을 검수합니다. |
| 최고 품질 · 3단계 | 검수한 뒤 말투·문장부호·자막 길이를 다듬습니다. |

기본 설정은 모든 단계에 메인 모델 하나를 사용합니다. **F2 → 번역 단계**에서 **단계별 AI 모델 직접 지정**을 켜면 단계마다 다르게 선택할 수 있습니다. **메인 모델 사용**으로 둔 단계는 메인 모델 변경을 따릅니다.

![Claude 설정 예시. 1차는 Sonnet 5.6, 2차는 Sonnet 5.6, 3차는 Opus 5.6을 사용합니다.](images/stages.png)

- **구간 번역**은 모두 번역을 끄고 `1-3` 또는 `1,3,5`처럼 실제 자막 순번을 입력합니다. 한 번에 최대 50개입니다.
- **모두 번역**은 시작 순번 하나를 넣으면 그 순번부터 끝까지 진행합니다. 시험한 구간을 다시 보내면 비용이 더 들 수 있습니다.
- **프롬프트 미리보기**에서 용어와 지시를 살펴보고 **AI 번역** 또는 Ctrl+Enter를 누릅니다. 전송 안내를 읽고 동의할 경우 진행합니다. 작업 중단을 눌러도 이미 전송된 요청은 처리될 수 있습니다.

### 토큰 가이드

메인 화면의 **T 토큰 가이드**를 열면 번역 범위와 단계, 활성 용어·스타일 수를 확인할 수 있습니다. 각 **T**에 마우스를 올리면 사용량이 달라지는 이유가 표시됩니다. 자동 재검수를 켜도 대상이 없으면 추가 요청이 발생하지 않습니다.

| 토큰 효율 | 같은 자막과 모델로 비교한 예시 |
| --- | --- |
| 5/5 | 빠른 번역 |
| 4/5 | 빠른 번역 후 일부 자막의 용어 재검수 |
| 3/5 | 정밀 번역 |
| 2/5 | 정밀 번역 후 일부 자막의 용어 재검수 |
| 1/5 | 최고 품질 |

점수가 높을수록 토큰을 적게 쓰는 예시입니다. 실제 토큰 수나 요금, 번역 품질을 측정한 값은 아닙니다. 개발자는 자막 번역 성능과 토큰 효율을 고려해 GPT 계열을 추천합니다. 결과와 비용은 모델·언어·분량에 따라 달라집니다.

**비용을 줄이려면** 모두 번역을 끄고 `1-3`처럼 짧은 구간을 입력하세요. 범위를 비우면 전체가 번역 대상입니다. 오타를 직접 수정하면 토큰을 쓰지 않습니다. **이 줄만 다시 번역**은 한 줄이어도 선택한 단계로 새 요청을 보냅니다.

<details>
<summary>현재 설정과 점수 비교 화면</summary>

![3단계 번역의 토큰 효율을 보여 주는 토큰 가이드](images/token-guide.png)

</details>

### 단계별 조합

**F2 → 번역 단계 → 최고 품질**을 선택하고 **단계별 AI 모델 직접 지정**을 켜면 아래 예시처럼 세 모델을 고를 수 있습니다. **실제 사용 모델** 열을 확인한 뒤 **확인**을 누르세요.

| 예시 | 1차 번역 | 2차 정확성 검수 | 3차 자막 감수 |
| --- | --- | --- | --- |
| A · Claude만 | Claude Sonnet 5.6 | Claude Sonnet 5.6 | Claude Opus 5.6 |
| B · GPT와 Claude | GPT-6.2 Sol | Claude Sonnet 5.6 | GPT-6.3 Astra |
| C · Gemini와 Claude | Gemini 4 Hydrogen | Claude Sonnet 5.6 | Claude Opus 5.6 |

![세 공급자 조합 예시. GPT-6.2 Sol 번역, Claude Sonnet 5.6 검수, Gemini 4 Hydrogen 감수](images/dev-mixed.png)

- 위 화면처럼 세 공급자를 쓰면 세 곳의 키와 전송 동의가 필요합니다. 2단계 모드에서는 3차에만 지정한 공급자의 키가 필요 없습니다. **직접 지정**을 끄면 모든 단계가 다시 메인 모델을 따릅니다.
- **프롬프트 미리보기**에서 단계별 모델과 용어를 확인하세요. 다른 공급자에게 앞뒤 자막, 이전 번역과 검수 결과가 전달될 수 있습니다. Opus 5.6은 보관 면제 자격을 갖춘 조직을 제외하고 30일 보관을 요구합니다. [보관 정책](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- **미해결 용어집 오류 자동 재검수**는 마지막 활성 모델로 해당 자막만 최대 한 번 더 확인합니다. 처리 시간과 요금이 늘어날 수 있습니다.
- 오류가 나면 다른 모델로 바꾸지 않습니다. 인증·결제 오류는 키와 잔액을 확인하세요. 속도 제한·과부하·시간 초과는 제한적으로 재시도합니다. 출력 한도로 잘린 응답은 적용하지 않으므로 범위를 줄이세요. [공식 오류 안내](https://platform.claude.com/docs/en/api/errors)
- 후속 검수에 실패하면 직전 정상 결과가 남습니다. 자막을 우클릭하고 **단계별 번역 결과 보기**에서 문장을 비교한 뒤 **적용**으로 복원하세요.

## 용어집

**F3**을 누르고 대상 언어와 템플릿을 선택합니다. 원본 단어와 번역 단어를 넣고 **추가/수정**을 누릅니다. 목록의 **적용 강도 ▼** 칸을 한 번 클릭해 해당 단어의 강도를 고르세요.

- **참고**는 문맥에 따라 다른 표현을 허용합니다.
- **표준**은 문법적 변형을 허용합니다. 러시아어 이름 `Анна`가 `Анны`로 바뀌는 등 확인 가능한 격변화는 허용합니다. 판단이 어려운 형태는 직접 확인하세요.
- **엄격**은 `방탄소년단 → BTS`처럼 대소문자와 공백까지 지킬 표기에 씁니다. 후속 단계에서 이미 지킨 엄격 표기가 깨지면 앞선 정상 번역을 유지합니다.
- **기본값 사용**은 템플릿의 강도를 따릅니다. `기본값(표준)`은 현재 표준을 상속한다는 뜻입니다. 직접 지정한 강도는 기본값을 바꿔도 유지됩니다.

![방탄소년단을 BTS로 등록하고 엄격을 선택한 용어집. 기본값 사용과 참고, 표준, 엄격을 고를 수 있습니다.](images/glossary.png)

여러 단어는 Ctrl 또는 Shift로 선택한 뒤 하단 **개별 강도**나 우클릭 메뉴로 함께 바꿉니다. 목록의 드롭다운은 누른 단어만 바꿉니다. 설정 창에서 **확인** 또는 Ctrl+S로 저장하고 **취소**로 변경을 버립니다. 기존 9열 CSV를 불러올 수 있고 11열 내보내기에는 기본·개별 강도가 포함됩니다.

**F2 → 번역 단계 → 미해결 용어집 오류 자동 재검수**는 기본으로 꺼져 있습니다. 켜면 자막별 검사를 거쳐 표준·엄격 용어 확인이 남은 자막만 마지막 모델로 최대 한 번 더 검수합니다. 참고 표현이나 불확실한 후보만 있으면 추가 검수를 하지 않습니다.

**프롬프트 미리보기**에서 활성 용어집, 자막별 후보와 지시문을 확인하세요. 기본적으로 활성 용어집 전체를 함께 보냅니다. 입력 한도에 가까우면 구간을 나누고, 그래도 모두 담기 어려우면 관련 용어를 우선합니다. 제외된 수와 이유는 **작업 내용**에서 확인하세요.

## 검토와 저장

1. **F4**로 다음 검토 항목에 이동합니다. 주황색 행에서 길이, 용어, 누락, 단계 실패를 확인합니다. **Ctrl+F**로 원문과 번역문을 찾습니다.
2. 자막 우클릭 → **단계별 번역 결과 보기**에서 문장을 비교하고 **적용**합니다. Ctrl+Z/Y로 적용을 되돌리거나 다시 적용할 수 있습니다. 후속 단계 실패 시 이전 번역이 남을 수 있으므로 경고도 읽으세요.
3. 번역 칸을 더블클릭해 수정합니다. 모든 칸을 채운 뒤 **병합하기** 또는 Ctrl+S로 새 이름의 SRT를 저장하세요. 원본 순번과 타임코드에 현재 번역문이 들어갑니다. 단계별 이력은 SRT에 저장되지 않습니다.
4. 다른 파일을 열기 전에 저장을 마치세요. 다음 원본을 열면 연결된 TXT가 맞는지 확인하세요.

<details>
<summary>단계별 결과와 복원 버튼 보기</summary>

![예시 자막 하나의 Sonnet 번역과 검수, Opus 감수 결과를 비교하고 적용하는 화면](images/dev-compare.png)

</details>

### 검토 사유와 빈줄 복구

![5번 자막에서 복수형을 확인하도록 하단에 표시한 예시](images/dev-main.png)

- **F4 또는 행 선택**으로 화면 하단에서 검토 이유를 읽습니다. 예시의 5번은 `battery`가 `six batteries`로 바뀌었습니다. 문맥에 맞는 복수형이라면 유지해도 됩니다. 길이 초과는 줄 번호와 초과한 글자 수, 강조된 구간을 확인하세요.
- **작업 내용**에서 사유별 자막 번호를 확인합니다. 한 자막에 사유가 여럿이면 각 분류에 표시하고 전체 개수에서는 한 번만 셉니다.
- **빈줄·줄바꿈**은 정상 응답을 보존하면서 형식과 줄바꿈을 PC에서 먼저 복구합니다. 해결하지 못한 자막은 번역·검수·감수 단계마다 같은 모델에 자막당 최대 한 번 더 요청할 수 있습니다. 여러 건은 나누어 보내며, 추가 비용이 발생할 수 있습니다. 용어집 자동 재검수 단계에서는 이 재시도를 하지 않습니다.
- **러시아어 자막**은 `…?`와 `?..`, `…`와 `...`처럼 원문의 부호와 순서를 구분합니다. 명백한 차이는 복원하고 애매한 표기는 검토 대상으로 남깁니다. 이름이 다르게 번역됐으면 관련 자막 번호와 두 표기를 비교하세요.
- **병합 전 확인**이 나타나면 누락이나 형식 문제가 있는 번호를 먼저 살펴보세요. 저장을 취소하고 수정할 수 있습니다. 경고를 무시하고 저장하기 전에 최종 번역문을 확인하세요.

## 비용과 개인정보

프로그램은 무료입니다. [ChatGPT 구독과 API 청구는 별도](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)입니다. 모델과 입력·출력 분량, 추가 단계, 재검수 및 재시도에 따라 비용이 달라집니다. 단계 수가 곧 요청 횟수는 아닙니다.

- **Gemini** · [사용량](https://aistudio.google.com/usage) · [결제](https://aistudio.google.com/billing) · [요금표](https://aistudio.google.com/docs/pricing) · [청구 안내](https://aistudio.google.com/docs/billing)
- **OpenAI** · [사용량](https://platform.openai.com/usage) · [결제](https://platform.openai.com/settings/organization/billing/overview) · [요금표](https://developers.openai.com/api/docs/pricing) · [사용량 권한과 표시 지연](https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs)
- **Claude** · [사용량](https://platform.claude.com/spending/api-usage) · [결제·크레딧](https://platform.claude.com/spending/billing) · [요금표](https://platform.claude.com/docs/en/about-claude/pricing) · [보관 정책](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)

올바른 조직·프로젝트와 기간을 선택해 실제 사용량을 확인하세요. AI 요청에는 활성 용어집과 지시문, 선택 범위 앞뒤 각 최대 5개의 원문과 사용 가능한 번역문, 이전 단계 결과와 검수 사유가 포함될 수 있습니다. 같은 파일에서 범위 밖의 관련 명칭과 번역 표기도 선별해 보낼 수 있습니다. 단계별로 공급자가 다르면 앞 모델의 결과가 다음 공급자에게 전달될 수 있습니다. 전송 권한이 있는 자료만 사용하세요. [개인정보 안내](../PRIVACY.md)

## 업데이트

자동 업데이트는 없습니다. 작업 저장 → 앱 종료 → [공식 릴리스](https://github.com/qwerzxc1090/SubBridgeAI/releases)에서 새 파일 받기 → [파일 확인](#파일-확인) → 새 폴더에서 실행 순서로 진행합니다. 같은 Windows 계정에서는 `%LOCALAPPDATA%\안김 소프트\SubBridgeAI`의 설정과 용어집이 유지됩니다. 포터블이지만 설정은 PC에 남습니다. [이전 버전 v0.1.0-beta.7](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7)로 돌아가기 전에는 용어집을 내보내고 호환성을 확인하세요.

## 자주 묻는 질문

**Claude가 보이지 않아요.** 창 제목의 버전을 확인하세요. Claude는 beta.7부터 지원합니다. beta.6 이하라면 [새 버전으로 업데이트](#업데이트)하세요. SRT를 열고 **모델 노출 → 전체**에서 Claude를 찾으세요. [F2 → 보안 → Claude API 키](#claude-키-등록)에 키를 등록하면 번역을 시작할 수 있습니다.

**Claude만 쓸 때도 키가 3개 필요한가요?** Claude 키 하나면 됩니다. 메인 모델을 Claude로 고르고 단계별 직접 지정을 끄세요. 직접 지정이 켜져 있다면 활성 단계의 **실제 사용 모델**을 모두 확인하세요.

**API 키가 없어도 되나요?** 네. [두 줄로 열기와 저장 연습](#키-없이-시작)을 해보세요. AI 번역은 사용하는 공급자의 키가 필요합니다.

**AI 모델 선택이 회색이에요.** 원문이 있는 SRT를 먼저 여세요. 모델이 안 보이면 모델 노출을 전체로 바꾸세요.

**401·403 또는 모델을 찾을 수 없다고 나와요.** 선택한 모델과 키의 공급자, 키 만료, 프로젝트 권한, 지역, 결제와 모델 지원 상태를 확인하세요. F2에서 검수 단계에 다른 공급자를 지정했는지도 확인하세요.

**429가 뜨거나 연결이 끊겼어요.** 속도 제한이면 잠시 기다립니다. 한도나 잔액 문제면 공급자 사용량을 먼저 확인합니다. 연결이 돌아오면 이미 완료된 구간을 확인하고 남은 범위만 다시 시도하세요.

**병합이 안 되거나 번역이 밀려요.** 빈 번역 칸이 하나라도 있으면 저장이 차단됩니다. 구간 번역만 했다면 남은 칸도 채우세요. TXT 줄 수가 다르면 경고가 떠도 불러올 수 있으니 처음 어긋난 줄부터 고치세요.

**문자가 깨지거나 원문이 너무 길어요.** 원본을 보관한 뒤 UTF-8 사본으로 확인하세요. 원문이 200자를 넘으면 AI 번역에서 제외됩니다. `<빈줄>`이나 길이 초과 안내가 실제 대사로 저장되지 않도록 직접 수정하세요. 번역 길이 경고는 기본 한 줄 45자이며 F2 → 도우미에서 조정할 수 있습니다.

**다음 실행 때 키가 사라졌어요.** 키 유지 방식을 확인하세요. 암호화 저장을 선택하지 않았다면 종료 후 다시 입력해야 합니다.

[질문 검색](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [질문하기](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [기능 제안](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) · [비공개 보안 신고](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

글을 쓸 때는 API 키·로그·설정·개인 자막 대신 직접 만든 짧은 예시를 사용하세요.

## 개발판

[빈줄 복구와 검토 사유, 토큰 가이드](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9)는 공개 베타에 포함되었습니다. [이전 버전](../CHANGELOG.md) · [현재 공개판 다운로드](#다운로드) · [키 없이 저장 연습](#키-없이-시작) · [FAQ](#자주-묻는-질문)
