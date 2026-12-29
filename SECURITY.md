# 보안 정책 / Security

[비공개 신고 / Report privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new) · [파일 확인](guide/ko.md#파일-확인) · [Verify downloads](guide/en.md#verify-your-file)

Only the newest public release receives security updates. Never post keys, headers, account information, settings, logs or private subtitles. Include the affected version, steps and impact in a private report. Remove all secrets from the evidence.

## 지원 버전

공개 베타 시작 후 최신 릴리스만 보안 업데이트 대상으로 지원합니다. 이전 버전에서 문제가 발생하면 먼저 최신 공식 릴리스로 재현 여부를 확인해 주세요.

## 취약점 비공개 신고

[GitHub Private Vulnerability Reporting](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)을 이용해 비공개로 신고해 주세요.

비공개 신고에도 비밀 값은 필요하지 않습니다. 공개 글과 댓글, 화면 캡처, 첨부 자료에서 다음 정보를 제거하세요.

- Gemini·OpenAI·Anthropic(Claude) API 키와 GitHub 토큰
- Authorization, x-api-key 헤더 및 키가 포함된 URL
- 개인 자막, 기밀 번역문, 로컬 사용자명과 전체 경로
- 암호화된 키가 들어 있는 `settings.json`

신고에는 영향받는 버전, 재현 순서, 예상 영향과 민감정보를 제거한 증거를 포함해 주세요. 신고를 확인한 뒤 재현·영향 평가·수정 및 공개 일정을 회신합니다.

## 배포 보안 원칙

- API 키와 사용자 데이터는 소스·EXE·릴리스 자산에 포함하지 않습니다.
- 깨끗한 커밋과 고유 버전 태그에서만 배포 빌드를 생성합니다.
- 소스 및 최종 EXE 비밀정보 검사를 통과해야 합니다.
- 릴리스 이력 검사에서는 소유자가 폐기를 확인한 정확한 과거 blob만 예외로 처리합니다. 현재 파일·EXE·ZIP 및 미확인 이력의 키에는 이 예외가 적용되지 않습니다.
- SHA-256 체크섬을 함께 게시하고, 코드 서명 도입 후 서명도 검증합니다.
- 게시 전에 릴리스 초안의 배포 파일을 검증합니다. 현재 공개 베타는 미서명이며 체크섬은 게시자 신원을 인증하지 않습니다.
