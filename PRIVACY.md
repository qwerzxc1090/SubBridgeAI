# 개인정보 및 외부 API 전송 안내

최종 수정일: 2026-12-30

**English summary** · Opening, editing and merging files do not require AI. AI requests include selected content, instructions and the full active target-language glossary, including unused entries and term strengths. Input limits may reduce the glossary. The log shows omissions. Up to five surrounding source cues and translations on each side, timing gaps and earlier results may also be sent to each selected provider. The app asks for consent again for this expanded scope. Larger requests can cost more. Another provider may receive those results. Use only authorized material and review provider terms and charges. The English and Korean editions store their interface languages separately. They share your other settings and glossary under the same Windows account. Settings and logs remain on your PC. Only the encrypted key option persists keys between sessions. [Costs and privacy](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#costs-and-privacy) · [Private reports](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

If local repair fails, the same provider and model may receive the affected cues again, individually or in smaller groups, with the relevant context and glossary. Each failed cue can be retried once per translation, review or polish stage. These requests can incur additional charges. Recovery diagnostics do not store the damaged response text.

프로그램/공급자: SubBridgeAI / 안김 소프트

## 적용 버전 / Versions

**v0.1.0-beta.9** · Google Gemini, OpenAI GPT, Anthropic Claude를 지원합니다. 단계별 모델을 다르게 지정하면 앞선 번역이 다른 공급자에게 전달될 수 있습니다. [키 설정](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#claude-키-등록) · [단계별 전송](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#단계별-조합)

**v0.1.0-beta.9** supports Gemini, GPT and Claude. Each active provider may receive earlier translations. [Key setup](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#set-up-a-claude-key) · [Combining models](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#combine-models-across-stages)

## 처리 개요

SubBridgeAI는 별도의 안김 소프트 서버나 사용자 계정을 운영하지 않습니다. 파일 열기·직접 편집·추출·병합에는 API 키가 필요하지 않습니다. 사용자가 AI 번역을 시작하면 활성 단계에서 선택한 공급자의 API로 자막 내용, 번역 지시, 대상 언어 및 해당 언어에서 선택한 활성 템플릿의 전체 용어와 적용 강도가 직접 전송됩니다. 자막에서 발견되지 않은 등록어도 포함되므로 입력 비용이 증가할 수 있습니다. 입력 한도로 모두 전달할 수 없으면 자막 관련 항목을 우선하고 제외 수와 사유를 작업 로그에 남깁니다. 기본으로 메인 모델 하나를 사용합니다. 단계별 모델을 직접 지정하면 각 공급자에게 해당 단계의 자료가 전송됩니다. 앱은 공급자별로 첫 전송 전에 동의를 요청합니다. 이전 전송 범위에만 동의한 경우 확장된 범위에 대해 다시 한 번 묻습니다.

문맥에는 선택 범위 밖의 앞뒤 원문과 사용 가능한 번역문이 각각 최대 5개까지 포함될 수 있습니다. 인접한 자막의 시간 간격과 연속 문장 후보도 포함될 수 있습니다. 검수·감수와 선택적 용어 재검수에는 다른 공급자의 모델이 작성한 결과를 포함해 직전 번역문과 자동 검사 결과가 전달될 수 있습니다.

같은 파일에서 위 범위 밖의 인물명, 직급, 회사명 등도 현재 대상과 관련이 있을 때 원어와 번역 표기를 선별해 보낼 수 있습니다. 직접 편집한 표기와 다른 공급자가 만든 번역도 포함될 수 있습니다. 참고 정보는 대상 언어와 활성 용어집 템플릿을 구분하고 영구 용어집에 자동으로 추가하지 않습니다. 검수 요청에는 길이가 초과된 표시 줄 번호와 길이, 제한, 초과분도 들어갈 수 있습니다.

자막 응답이 누락되거나 형식을 복구하지 못하면 같은 공급자와 모델에 해당 자막, 오류 유형과 줄 수, 관련 문맥, 활성 용어집 등을 다시 보낼 수 있습니다. 실패한 자막이 여럿이면 나눠서 요청합니다. 번역·검수·감수 단계별로 자막당 최대 1회이며 추가 요금이 발생할 수 있습니다. 프로그램 내부의 응답 형식·줄바꿈 복구와 병합 저장에는 추가 API 요청이 없습니다. 복구 기록에는 자막 번호, 처리 단계, 오류 유형과 건수 등을 사용하며 손상된 응답 원문은 저장하지 않습니다.

사용자는 전송할 자막에 대한 적법한 권한이 있어야 하며 개인정보·기밀·미공개 자료를 보내기 전에 해당 API 공급자의 정책을 확인해야 합니다.

## API 키

- API 키는 사용자가 직접 입력하며 프로그램 제작자의 공용 키는 포함하지 않습니다.
- 1회·실행 중·시간제한 모드는 키를 파일에 저장하지 않습니다. 시간제한 키는 진행 중인 번역이 끝난 뒤 만료 처리합니다.
- 로컬 저장을 선택하면 Windows DPAPI로 암호화하여 현재 Windows 사용자 계정에서만 복호화할 수 있게 저장합니다.
- 설정, 암호화된 키, 용어집, 로그는 `%LOCALAPPDATA%\안김 소프트\SubBridgeAI`에 보관합니다.
- API 키는 번역 요청을 위해 실행 중 메모리에 복호화될 수 있습니다. DPAPI는 실행 중인 악성 프로그램이나 이미 침해된 Windows 계정까지 방어하지 못합니다.
- API 키와 Authorization 헤더 형태는 앱 로그에서 마스킹하며 Git/릴리스 보안 검사 대상입니다.

## 공급자별 유의사항

OpenAI API 요청은 응답 객체의 애플리케이션 상태 저장을 줄이기 위해 `store=false`를 사용합니다. 다만 OpenAI의 악용 방지 로그 등 공급자 차원의 보관에는 별도 정책이 적용될 수 있습니다. OpenAI는 API 데이터를 사용자가 명시적으로 동의하지 않는 한 모델 학습에 사용하지 않는다고 안내합니다.

Gemini API의 무상 서비스는 입력과 출력이 제품 개선에 사용되거나 사람이 검토할 수 있습니다. 민감하거나 기밀인 자료에는 유상 서비스 및 해당 계약 조건을 검토하세요. Gemini API 이용에는 공급자가 정한 연령·대상 서비스 제한이 적용됩니다.

Claude Sonnet 5.6, Claude Opus 5.6, Claude Haiku 5.5는 Anthropic의 API 보관 정책을 따릅니다. 특히 Opus 5.6은 보관 면제 자격이 있는 조직을 제외하고 30일 보관이 필요합니다. 앱에서 API 키를 지워도 공급자가 이미 받은 자료가 삭제되거나 키가 폐기되지는 않습니다.

**Claude API** · Use a [single-workspace API key](https://platform.claude.com/keys/api-keys) under **F2 → Security → Claude API key**. The app requests consent before first use. The next stage can receive output from a different provider. Opus 5.6 requires 30-day retention unless your organization qualifies for zero data retention. Removing a key locally does not revoke it or delete prior transfers.

공급자별 공식 정책을 확인하세요.

- [OpenAI API 데이터 관리](https://developers.openai.com/api/docs/guides/your-data)
- [Google Gemini API 추가 이용약관](https://aistudio.google.com/docs/terms)
- [Google Gemini API 키 보안](https://aistudio.google.com/docs/api-key)
- [Anthropic API 데이터 보관 정책 / Retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) · [Claude 키 발급 안내 / Key setup](https://platform.claude.com/docs/en/get-api-key)

## 로컬 데이터와 삭제

프로그램은 설정, 용어집, 화면 배치 및 작업 로그를 로컬에 저장할 수 있습니다. 한국어판과 영어판은 메뉴 언어를 따로 기억하며 같은 Windows 계정에서 나머지 설정과 용어집을 공유합니다. 프로그램의 보안 설정에서 공급자별 키 또는 모든 키를 삭제할 수 있습니다. 전체 로컬 데이터는 프로그램 종료 후 위 Local AppData 폴더를 사용자가 직접 삭제하여 제거할 수 있습니다.

## 비용과 번역 결과

사용한 공급자 계정에서 API 요금과 할당량을 확인하세요. Claude를 사용한다면 [Anthropic 사용량](https://platform.claude.com/spending/api-usage)과 [요금표](https://platform.claude.com/docs/en/about-claude/pricing)도 확인하세요. [Google 정책](https://aistudio.google.com/docs/models/gemini-4-argon)에 따라 신규 프로젝트는 Gemini 4 Argon을 호출할 수 없고 기존 요청은 [유료 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)으로 연결됩니다. beta.7부터 저장된 Argon 선택을 Carbon으로 바꿉니다. AI 번역은 부정확할 수 있으므로 게시·배포·업무 사용 전에 반드시 검수하세요.

## 문의

일반 문의는 [질문·답변](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80), 재현 가능한 오류는 [오류 신고](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml), 보안 취약점은 [GitHub Private Vulnerability Reporting](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)을 사용합니다. 앱은 피드백과 사용 기록을 자동 전송하지 않습니다.
