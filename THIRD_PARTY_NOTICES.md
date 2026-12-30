# 외부 구성요소 안내 / Third-party notices

SubBridgeAI 자체 코드는 [Freeware License](LICENSE)를 따릅니다. 아래 제3자 구성요소는 각 프로젝트의 별도 라이선스를 따르며, 이 문서는 해당 권리를 제한하지 않습니다.

## 공개판 v0.1.0-beta.9 / Current download

| 구성요소 | 용도 | 라이선스/공식 정보 |
|---|---|---|
| Python 3.12.16 | 애플리케이션 런타임 | [PSF License](https://docs.python.org/3/license.html) |
| Tcl/Tk 8.6 / tkinter | Windows UI | [Tcl/Tk License](https://www.tcl-lang.org/software/tcltk/license.html) |
| PyInstaller 6.22.0 | 단일 EXE 패키징 | [PyInstaller licensing](https://pyinstaller.org/en/stable/license.html) |
| Pillow 13.0.0 | 아이콘 및 이미지 처리 | [Pillow license](https://github.com/python-pillow/Pillow/blob/main/LICENSE) |
| Google Gen AI Python SDK 2.17.0 | Gemini API 연결 | [Apache License 2.0](https://github.com/googleapis/python-genai/blob/main/LICENSE) |
| OpenAI Python SDK 2.53.0 | OpenAI API 연결 | [Apache License 2.0](https://github.com/openai/openai-python/blob/main/LICENSE) |
| Anthropic Python SDK 2.25.0 | Claude API 연결 | [Apache-2.0, 이전 MIT 기여분 포함](https://pypi.org/project/anthropic/2.25.0/) |

[Claude 키 등록](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/ko.md#claude-키-등록) · [Set up Claude](https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md#set-up-a-claude-key) · [개인정보와 전송 안내 / Privacy](PRIVACY.md)

## v0.1.0-beta.9 빌드 환경 / Build environment

아래는 이 버전을 만들 때 사용한 Python 환경의 패키지 목록입니다. 빌드 도구도 포함하므로 실행 파일에 모두 들어 있다는 뜻은 아닙니다. 라이선스 표기는 설치 패키지의 메타데이터를 요약한 것입니다. 구체적인 조건과 별도 제공 구성요소는 각 프로젝트의 해당 버전 고지를 확인하세요.

The inventory includes build tools and dependencies present in the Windows build environment. It is not a list of every file shipped inside the EXE. License names summarize package metadata. Refer to the notices of the corresponding project and version for the applicable terms.

<details>
<summary>패키지 43개 보기 / Show 43 packages</summary>

| Package | Version | License metadata |
| --- | --- | --- |
| altgraph | 0.17.5 | MIT |
| annotated-types | 0.8.0 | MIT |
| anthropic | 2.25.0 | Apache-2.0 |
| anyio | 4.14.2 | MIT |
| certifi | 2026.7.22 | MPL-2.0 |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.4.9 | MIT |
| colorama | 0.4.6 | BSD |
| cryptography | 50.0.0 | Apache-2.0 OR BSD-3-Clause |
| distro | 1.9.0 | Apache License, Version 2.0 |
| docstring_parser | 0.18.0 | MIT |
| google-auth | 2.56.3 | Apache 2.0 |
| google-genai | 2.17.0 | Apache-2.0 |
| h11 | 0.16.0 | MIT |
| httpcore | 1.0.9 | BSD-3-Clause |
| httpcore2 | 2.18.4 | BSD-3-Clause |
| httpx | 0.28.1 | BSD-3-Clause |
| httpx2 | 2.18.4 | BSD-3-Clause AND MIT |
| idna | 3.18 | BSD-3-Clause |
| jiter | 0.16.0 | MIT |
| openai | 2.53.0 | Apache-2.0 |
| opentelemetry-api | 1.46.2 | Apache-2.0 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pefile | 2024.8.26 | MIT |
| pillow | 13.0.0 | MIT-CMU |
| pyasn1 | 0.6.4 | BSD-2-Clause |
| pyasn1_modules | 0.4.2 | BSD |
| pycparser | 3.0 | BSD-3-Clause |
| pydantic | 2.13.4 | MIT |
| pydantic_core | 2.46.4 | MIT |
| pyinstaller | 6.22.0 | GPLv2-or-later with PyInstaller exception |
| pyinstaller-hooks-contrib | 2026.6 | Apache Software License, GPLv2 (see package notices) |
| pywin32-ctypes | 0.2.3 | BSD-3-Clause |
| requests | 2.34.2 | Apache-2.0 |
| setuptools | 84.0.0 | MIT |
| sniffio | 1.3.1 | MIT OR Apache-2.0 |
| tenacity | 9.1.4 | Apache 2.0 |
| tqdm | 4.70.0 | MPL-2.0 AND MIT |
| truststore | 0.10.5 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| typing-inspection | 0.4.3 | MIT |
| urllib3 | 2.7.0 | MIT |
| websockets | 16.1.1 | BSD-3-Clause |

</details>

[포터블 ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip)의 `THIRD_PARTY_NOTICES.md` 부록에서 설치 패키지에서 가져온 라이선스와 고지 원문을 확인할 수 있습니다.

The appendix in `THIRD_PARTY_NOTICES.md` in the [English portable ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) includes license and notice texts from the installed packages.
