# 변경 내역 / Release history

[다운로드 안내](README.md) · [모든 공개 릴리스 / All releases](https://github.com/qwerzxc1090/SubBridgeAI/releases)

| 버전 / Version | 주요 변경 / Highlights |
| --- | --- |
| **[v0.1.0-beta.9](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9)** · 2026-12-30 | 빈줄 복구, 용어집·러시아어 검수, F4 사유와 토큰 가이드 · Cue recovery, glossary checks, review details and token guide |
| [v0.1.0-beta.8](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.8) · 2026-12-29 | 한국어·영어 UI 전환, 영어 기본 EXE와 ZIP, 배율별 레이아웃 / English UI, separate English downloads and adaptive layouts |
| [v0.1.0-beta.7](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7) · 2026-12-29 | Claude 모델 3개, 단계별 교차 검수, Argon 설정 이전 / Three Claude models, mixed-provider review and Argon migration |
| [v0.1.0-beta.6](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.6) · 2026-12-29 | 1~3단계 번역, 자막별 용어 확인·추가 검수, 결과 비교와 복원 / Up to three stages, selective glossary review and result comparison |
| [v0.1.0-beta.5](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.5) · 2026-10-27 | 모델 노출 설정, 추천·사용자 정의 목록, 한·영 설명서 / Model visibility, recommended and custom lists, bilingual manuals |

공개 버전은 모두 미서명 Windows x64 베타입니다. beta.1~4는 과거 개발 기록입니다. [지원 모델 확인](guide/ko.md#모델-선택)

All public releases are unsigned Windows x64 betas. Entries for beta.1–4 describe earlier development. [Check current models](guide/en.md#models).

## [0.1.0-beta.9] - 2026-12-30

[한국어 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip) · [한국어 EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.exe) · [English ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) · [English EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe) · [Release notes](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9)

- 잘린 응답에서 정상 자막을 보존하고 줄바꿈과 형식 오류를 먼저 PC에서 복구합니다. 남은 자막만 같은 모델에 제한적으로 다시 요청합니다.
- 1~3단계 번역·검수에서 이전 정상 결과를 보호합니다. 활성 용어집 전체와 적용 후보를 미리 확인하고 미해결 표준·엄격 용어를 추가로 검수할 수 있습니다.
- 러시아어 이름의 문법적 변형, 파일 내 명칭 일관성, `…?`와 `?..` 같은 원문 특수 문장부호 검사를 개선했습니다.
- F4 검토 사유, 초과 글자 강조, 사유별 작업 로그와 병합 전 확인을 추가했습니다. 영어판의 번역 완료 창을 열 때 발생하던 멈춤도 보완했습니다.
- [T 토큰 가이드](guide/ko.md#토큰-가이드)에 상대적인 효율 예시와 개발자의 GPT 추천을 담았습니다. 재시도·재검수는 추가 비용이 발생할 수 있습니다.

### English highlights

- Recover formatting locally and preserve valid cues from incomplete responses. Only unresolved cues are retried, with limits.
- Protect earlier translations across one to three stages, preview the full active glossary and recheck outstanding terms.
- Improved checks cover inflected Russian names, consistent spelling across cues and original punctuation.
- See why each cue was flagged with F4, highlight excess characters, check the activity log and review warnings before merging. The report now reuses the progress font to avoid a freeze observed in English.
- Compare settings in the [Token guide](guide/en.md#token-guide) and read the developer’s GPT recommendation. Scores are relative. Retries and rechecks can incur additional costs.

## [0.1.0-beta.8] - 2026-12-29

[한국어 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.8/SubBridgeAI-v0.1.0-beta.8-windows-x64.zip) · [한국어 EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.8/SubBridgeAI-v0.1.0-beta.8-windows-x64.exe) · [English ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.8/SubBridgeAI-v0.1.0-beta.8-windows-x64-en.zip) · [English EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.8/SubBridgeAI-v0.1.0-beta.8-windows-x64-en.exe) · [Release notes](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.8)

- [언어 설정](guide/ko.md#메뉴-언어)에서 한국어, 영어, Windows 표시 언어에 맞추기를 선택할 수 있습니다. 확인하면 자막과 번역 대상 언어를 유지한 채 화면이 바뀝니다.
- 글자 폭과 화면 배율에 따라 메뉴와 강도 목록의 너비를 조절합니다. 창이 좁으면 도구 모음이 여러 줄로 나뉩니다.
- [Switch the interface](guide/en.md#interface-language) without losing edits. The English edition starts in English. Each edition remembers its language, while the glossary and other settings are shared.
- Menus and glossary controls adapt to text width and display scaling. Translation and glossary rules are unchanged.

## [0.1.0-beta.7] - 2026-12-29

### Claude API와 단계별 교차 검수

- Claude Sonnet 5.6, Claude Opus 5.6, Claude Haiku 5.5를 추가했습니다. Gemini·GPT·Claude 각 3개씩 9개를 추천합니다. 전체 목록은 15개입니다.
- [한 워크스페이스용 Claude 키](https://platform.claude.com/keys/api-keys)를 **F2 → 보안 → Claude API 키**에 등록하세요. 각 공급자의 키 보관 방식과 첫 전송 동의를 따로 관리합니다.
- 기본은 메인 모델 하나입니다. **F2 → 번역 단계 → 단계별 AI 모델 직접 지정**을 켜면 세 공급자를 조합할 수 있습니다. 미해결 용어 재검수에는 마지막 활성 모델을 사용합니다. 후속 검수에 실패해도 직전 정상 결과를 유지합니다.
- [Gemini 4 Argon](https://aistudio.google.com/docs/models/gemini-4-argon) 항목을 제거하고 기존 선택을 [유료 전용 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 이전합니다. 중복을 제거하고 최초 한 번 안내합니다. 과거 이력과 통계는 유지합니다.
- 설정을 닫고 번역할 때 용어집 편집기의 화면 변수가 작업 스레드에서 뒤늦게 정리되던 문제를 수정했습니다.
- AI 키 없이도 열기·편집·추출·병합이 가능합니다. [다운로드](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7) · [사용 방법과 예시](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#단계별-조합) · [개인정보](PRIVACY.md)

**English** · This beta adds Claude Sonnet 5.6, Opus 5.6 and Haiku 5.5. Add a [single-workspace Claude key](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#set-up-a-claude-key) in F2 Security. The main model is used by default. [Select models by stage](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#combine-models-across-stages) to combine Gemini, GPT and Claude. The last active model handles optional glossary review. Failed reviews preserve valid translations. Saved Argon choices migrate to paid-only Carbon. History is preserved. Closing settings now releases the glossary editor before a translation starts. Offline editing and merging need no key.

## [0.1.0-beta.6] - 2026-12-29

### 1~3단계 번역 기능 추가

- **빠른 번역**은 번역만, 기본값인 **정밀 번역**은 정확성 검수까지, **최고 품질**은 말투와 자막 길이 감수까지 진행합니다. 기존처럼 한 단계만 사용하려면 빠른 번역을 선택하세요.
- F2에서 각 단계에 메인 모델이나 별도 모델을 지정할 수 있습니다. 앱의 모델 목록을 Gemini 7개와 GPT 6개로 갱신하고 이전 모델 설정을 새 목록에 연결했습니다.
- 연속된 자막을 묶어 앞뒤 문맥을 전달합니다. 응답의 자막 번호와 내용을 검사하고, 일부가 빠지면 해당 자막을 개별 재시도합니다. 후속 단계가 실패하면 앞서 성공한 번역을 유지합니다.
- 진행 창에서 단계와 모델을, 완료 창에서 수정 및 검토 건수를 확인할 수 있습니다. F4로 검토할 자막을 찾고 우클릭으로 단계별 결과를 비교·적용할 수 있습니다. 적용 후 Ctrl+Z와 Ctrl+Y를 지원합니다.
- 여러 단계와 선택적 용어 재검수는 시간과 API 사용량을 늘릴 수 있습니다. 단계별 전송 범위와 다른 공급자 간 결과 전달을 [개인정보 안내](PRIVACY.md)에 명시했습니다.

### 용어집 추가 검수와 기존 적용 방식 개선

기존의 전체 용어집 지시 방식에서 자막별 관련 용어를 골라 번역 후 표기를 검사하는 방식으로 변경했습니다. F2 → 번역 단계에서 **미해결 용어집 오류 자동 재검수**를 켜면 마지막 모델로 표준·엄격 용어 확인이 남은 자막만 최대 한 번 더 검수합니다. 기본은 꺼짐입니다. 후속 단계에서 이미 지킨 엄격 표기가 깨지면 직전 문장을 유지합니다.

- F3에서 참고·표준·엄격을 템플릿 기본값 또는 단어별로 지정합니다. 목록의 화살표를 한 번 클릭하면 한 단어만 바꿀 수 있습니다. 기본값을 따르는 단어에는 현재 강도도 표시합니다.
- 기본 강도와 개별 칸에 도움말을 추가했습니다. 여러 단어는 하단 편집 영역이나 우클릭 메뉴에서 일괄 변경할 수 있습니다.
- 긴 표현, 조사, 호칭과 표기 차이를 고려해 용어를 찾습니다. 문법적 변형 가능성과 엄격 표기 위반을 구분합니다.
- 기존 9열 CSV를 지원하며 11열로 내보내면 기본 강도와 개별 강도가 함께 저장됩니다. 언어·템플릿 전환 시 입력 유실과 손상된 설정 덮어쓰기를 방지하도록 개선했습니다.

### 편집과 실행 환경

- 메인 창과 설정 탭, 도구 설명의 배치를 조정했습니다. 편집 중 Ctrl+S를 눌러도 수정한 문장이 병합 파일에 들어갑니다.
- 번역 중단과 재시도, 여러 공급자의 일회용 키 정리, Windows 실행 파일의 API 보안 연결 초기화 처리를 개선했습니다.
- Windows 앱 아이콘 처리에 사용하는 Pillow를 12.3.0에서 13.0.0으로 업데이트했습니다.

## [0.1.0-beta.5] - 2026-10-27

- 소유자 승인에 따라 공개 베타에만 명시적 미서명 배포 허용, 정식 서명·키 검사·체크섬 검증 유지
- F2 설정에 모델 탭 추가: 노출 방식·사용자 정의 모델 편집, 확인 시 상단 목록과 동기화
- 모델 노출 설정 추가: 추천(기본, 공급자별 3개) / 전체 / 사용자 정의, 사용자 선택 목록 저장·복원
- GPT-6.1 Sol을 GPT 목록 첫 번째에 추가하고 지원되는 추론 설정 low로 API 요청
- 번역 언어 선택 오른쪽 ?에 모델별 지원 추론 강도와 용도를 안내하는 툴팁 추가
- 상단 매뉴얼 도움말의 붉은 알림 기호 제거
- 모델 선택 목록의 중복 공급자명과 추론 정보를 제거하고 추론 안내는 ? 툴팁으로 제공

- 공인 OV Authenticode 정식 서명 정책 및 공개 베타 전용 미서명 예외 추가
- 깨끗한 Windows 10/11 x64 환경 호환성 시험 예정

- 소유자가 폐기를 확인한 6개 과거 Git blob을 릴리스 이력 검사에서만 예외로 처리
- 현재 소스·EXE·ZIP의 키 검사와 미확인 이력 키 차단은 유지
- 공개 베타 v0.1.0-beta.5 및 한국어·영어 설명서 준비

## [0.1.0-beta.4] - 2026-10-23

- 한국어 readme.txt 및 영어 readme_en.txt 최종 사용자 설명서 추가
- 앱 상세 도움말과 한국어 배포 설명서를 같은 원본으로 동기화
- EXE와 두 설명서·고지 문서를 포함하는 포터블 ZIP 및 체크섬 생성
- EXE 압축 내용과 ZIP 구성원을 포함한 비밀정보 검사 및 Git 이력 검사 추가

## [0.1.0-beta.3] - 2026-10-23

- Gemini 4 Argon 선택 모델 추가
- GitHub 공개 베타용 피드백 링크와 Issue 양식, 포터블 실행 및 수동 업데이트 안내 추가

## [0.1.0-beta.2] - 2026-09-28

- GPT-6 Sol 및 GPT-6 Luna 선택 모델 추가
- GPT 모델 목록을 GPT-6 먼저, GPT-5.6 다음으로 표시하고 각 세대에서 Sol → Terra → Luna 순으로 정렬
- GPT-6 번역 결과의 병합 파일명에 모델 접미사 반영

## [0.1.0-beta.1] - 2026-08-22

- Freeware EULA 및 공급자 `안김 소프트` 정보 추가
- README, 개인정보 안내, 보안 정책, 제3자 고지 추가
- 사용자 데이터를 EXE 및 소스 폴더와 분리해 Local AppData에 저장
- OpenAI Responses 요청에 `store=false` 적용
- 로그의 API 키·Authorization 정보 마스킹
- Gemini 3.7 Flash 및 3.1 Pro Preview 모델 구성, 구버전 모델 설정 이전
- 요청 단위 10~100줄(기본 30줄) 및 입력/결과 자막 수 1:1 검증
