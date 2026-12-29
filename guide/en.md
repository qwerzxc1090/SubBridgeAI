# SubBridgeAI user guide

[Home](../README.md) · [한국어](ko.md) · **v0.1.0-beta.6** · 2026-12-29

[Download](#download) · [Work offline](#work-offline) · [API keys](#api-keys) · [Models](#models) · [Translation modes](#translation-modes) · [Glossary](#glossary) · [Review and save](#review-and-save) · [Costs](#costs-and-privacy) · [FAQ](#faq)

## Download

SubBridgeAI is a free Windows 10/11 x64 subtitle editor with a Korean interface. No installer, Python or GitHub account is needed. **Choose one download.**

| File | How to use it |
| --- | --- |
| [Portable ZIP · recommended](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.zip) | Right-click → **Extract All** → run the EXE. Includes both manuals, license, terms, privacy, security and third-party notices. |
| [Standalone EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.exe) | Save it in a folder of your choice. Verify the file, then double-click it. |
| [Manuals only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-user-guides-ko-en.zip) | Extract and open `readme_en.txt` or `readme.txt`. No app included. |

On the [release page](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.6), expand **Assets**. Files ending in `.sha256` are checksums. **Source code** and **Code → Download ZIP** contain public documentation only. The app is proprietary [freeware](../LICENSE).

### Verify your file

1. Open the matching checksum for the [portable ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.zip.sha256), [EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-windows-x64.exe.sha256) or [manuals](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.6/SubBridgeAI-v0.1.0-beta.6-user-guides-ko-en.zip.sha256).
2. Open PowerShell in the download folder. Run **only the line for your file**. Adjust the name if your browser renamed it.

```powershell
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.6-windows-x64.zip" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.6-windows-x64.exe" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.6-user-guides-ko-en.zip" -Algorithm SHA256
```

3. Compare all 64 characters of **Hash** with the first 64 characters in the matching checksum file. Check a ZIP before extracting it. If they differ, stop and download again from the official release.

This beta is unsigned. Windows may warn that the publisher is unknown or that the app has limited reputation. A matching hash verifies that the file matches the published download. It cannot establish the publisher's identity or guarantee safety. Keep security protections enabled. If the source is uncertain or malware is detected, stop and [report it privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new).

[Microsoft SmartScreen guidance](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Work offline

Read the terms on first launch and continue if you agree. Open a timed SRT file with **파일 열기** (Open file). A plain TXT source has no timecodes. You can do all of the following without an API key.

- **Translate by hand.** Double-click a cell in the right-hand translation column. Press Enter to apply or Esc to cancel.
- **Use another translation tool.** Choose **추출하기** (Extract) to export the source as TXT. Keep one line per subtitle in the same order. Use `<br/>` for a line break within one subtitle. Import the translation with **번역 TXT 열기** (Open translated TXT).
- Continue to [Review and save](#review-and-save). You can skip AI translation.

<details>
<summary>Try merging two example subtitles</summary>

In Notepad, save the following as `sample.srt` using UTF-8 and the **All files** type.

```text
1
00:00:01,000 --> 00:00:03,000
창문을 열까요?

2
00:00:04,000 --> 00:00:06,000
네, 좋아요.
```

Save these two lines as `sample.txt` in UTF-8.

```text
Shall I open the window?
Yes, please.
```

Open the SRT with **파일 열기**, then the TXT with **번역 TXT 열기**. Check both rows and press Ctrl+S to save `sample-en.srt`. It should have the original times and the two English lines.

</details>

![SubBridgeAI with sample data. Timecodes are on the left, Korean source in the middle and sample Russian translations on the right.](images/main.png)

## API keys

**Only AI translation requires a key.** Start with one provider. Keep keys out of posts, chat and screenshots.

### Google Gemini

1. Sign in to [Google AI Studio](https://aistudio.google.com/api-keys). Check availability and terms for your region.
2. Select **Create API key** and choose or create a project. If your project is missing, check **Projects**, import the project if needed and confirm access.
3. Copy the key into **F2 → 보안** (Security) **→ Gemini API 키**. [Google key guide](https://aistudio.google.com/docs/api-key)

### OpenAI

1. Sign in to [OpenAI Platform](https://platform.openai.com/api-keys). Check the organization and project.
2. Choose **Create new secret key** and copy the key when it appears. You can only see the full secret at creation.
3. Paste it into **F2 → 보안 → ChatGPT API 키**. This field takes an OpenAI API key. [OpenAI key guide](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key)

### Save or remove a key

Under **키 유지** (Key retention), try **이번 실행 동안만** (This session) and click **확인** (OK). **1회 사용 후 삭제** clears the key after one job, including all its stages and retries. **시간제한** postpones expiry during an active job. **이 PC에 암호화 저장** stores an encrypted key for the current Windows account.

To delete keys, use the provider's delete button or **모든 API 키 삭제** (Delete all keys), then confirm the settings. Revoke a leaked key at the provider immediately and replace it.

## Models

1. Load the source SRT first. Select **AI 모델** and the target language to its right. The language beside **추출하기** affects the exported TXT filename.
2. In **모델 노출 → 추천** (Visibility → Recommended), choose a model your account can access. Start with one main model for all stages.
3. Choose **전체** (All) or **사용자 정의** (Custom) to change the list. You can also edit it in **F2 → 모델** (Models).

| Provider | Recommended list in the app |
| --- | --- |
| Gemini | 4 Hydrogen (initial selection), 4 Neon, 3.5 Flash-Lite |
| OpenAI | GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna |

Try Gemini 3.5 Flash-Lite or GPT-6 Luna on a short draft, then compare the result and cost. The list shows names included in the app. Access and pricing depend on your project and provider.

**Gemini 4 Argon** still appears in beta.6. [Google's deprecation notice](https://aistudio.google.com/docs/deprecations) says that since December 15, 2026, new projects cannot call Argon and existing projects' requests route to Carbon. Check rates and choose Carbon or Neon from **전체** if available.

## Translation modes

| Mode | What it does |
| --- | --- |
| 빠른 번역 · Quick | One pass translates using the surrounding dialogue. |
| 정밀 번역 · Precise **(default)** | Two passes add a check for meaning, omissions, numbers and grammar. |
| 최고 품질 · Highest quality | Three passes include a final edit for dialogue, punctuation and length. |

In **F2 → 번역 단계** (Translation stages), enable **단계별 AI 모델 직접 지정** to assign each stage a model. **메인 모델 사용** follows changes to the main model. Mixing providers requires both keys and consent for each provider.

![Example settings with the main model for stages one and three and a separate model for stage two.](images/stages.png)

- To try a **range**, turn off **모두 번역** (Translate all). Enter subtitle numbers such as `1-3` or `1,3,5` under **번역 범위** (Range). Select at most 50 subtitles at once.
- For **the rest of the file**, enable **모두 번역** and enter one starting number. Repeating a range can incur more charges.
- Check **프롬프트 미리보기** (Prompt preview) for instructions and terms. Press **AI 번역** or Ctrl+Enter, review the data transfer notice and continue if you agree. A request already sent may finish even after you stop the job.

## Glossary

Press **F3**. Select a language and template. Enter the original and translated terms, then choose **추가/수정** (Add/edit). Click a cell in **적용 강도 ▼** once to set a rule for that term.

- **참고** (Reference) allows context-dependent alternatives.
- **표준** (Standard) permits grammatical changes. A form such as `Анны` for `Анна` may be marked for human review.
- **엄격** (Strict) checks exact spelling, capitalization and spaces. If a later pass breaks a previously correct spelling such as `Xdiz`, the app retains the earlier text.
- **기본값 사용** (Inherit) follows the template. `기본값(표준)` means the inherited level is currently Standard. Explicit overrides stay unchanged when you edit the default.

![Glossary dropdown with inherited, Reference, Standard and Strict levels.](images/glossary.png)

Select several terms with Ctrl or Shift and use **개별 강도** below the list or the right-click menu for a bulk change. A dropdown in the list edits just its own term. Save with **확인** or Ctrl+S in Settings. **취소** cancels edits. The app reads older nine-column CSV files. Eleven-column exports include template and individual levels.

**F2 → 번역 단계 → 미해결 용어집 오류 자동 재검수** (Automatic glossary review) is off by default. If enabled, the last model checks only subtitles with unresolved Standard or Strict terms, at most once more. Reference or uncertain matches alone do not trigger another pass.

## Review and save

1. Use **F4** to reach the next warning. Review orange rows for length, glossary, missing text and failed stages. Use Ctrl+F to search both columns.
2. Right-click a row → **단계별 번역 결과 보기** (Compare stages) → **적용** (Apply). Ctrl+Z/Y undoes or redoes the change. Read the warnings even if a failed stage left an earlier translation in place.
3. Double-click translations to make corrections. Fill every translation cell, then click **병합하기** (Merge) or press Ctrl+S in the main window to save under a new name. The SRT contains the current translation and original timing, without stage history.
4. Save before opening another source and check that the associated TXT belongs to the new file.

## Costs and privacy

The program is free. [OpenAI bills API usage separately from ChatGPT](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform). Cost depends on the model, input, output, stages, glossary review and retries. One stage can involve several requests.

- **Gemini** · [Usage](https://aistudio.google.com/usage) · [Billing](https://aistudio.google.com/billing) · [Prices](https://aistudio.google.com/docs/pricing) · [Billing guide](https://aistudio.google.com/docs/billing)
- **OpenAI** · [Usage](https://platform.openai.com/usage) · [Billing](https://platform.openai.com/settings/organization/billing/overview) · [Prices](https://developers.openai.com/api/docs/pricing) · [Permissions and reporting delays](https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs)

Check the correct organization, project and date range. AI requests may include instructions, related terms, up to five source subtitles on either side of the selection, previous translations and review findings. A later provider can receive another provider's output. Only send material you are authorized to share. [Privacy notice](../PRIVACY.md)

## Update

There is no automatic updater. Save and close the app. Choose the new file from [Releases](https://github.com/qwerzxc1090/SubBridgeAI/releases), [verify it](#verify-your-file) and run it from a fresh folder. Settings and glossary remain under `%LOCALAPPDATA%\안김 소프트\SubBridgeAI` for the same Windows user. Export your glossary and check compatibility before reverting to [beta.5](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.5).

## FAQ

**Why is the model list disabled?** Open an SRT containing source text first. Select **전체** to show all models.

**Why do I get 401, 403 or model not found?** Check provider, key expiry, project permissions, region, billing and model availability. Check for a different review provider under F2 as well.

**What if I get 429 or lose the connection?** Wait for a temporary rate limit to clear. For quota or balance problems, check the provider dashboard. Check completed rows before restarting the remaining range.

**Why can't I save, or why is the translation out of sync?** An empty translation blocks saving. Complete the remaining cells after a partial translation. A TXT count mismatch triggers a warning but may still load. Start correcting at the first shifted line.

**What about unreadable text or long lines?** Keep the original and try a UTF-8 copy. The app skips source subtitles longer than 200 characters during AI translation. Replace placeholders such as `<빈줄>` manually. Translation length warnings default to 45 characters per display line. Change this in F2 → 도우미.

**Why did the key disappear?** Check key retention. Only encrypted storage persists between launches.

[Search questions](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Ask](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) · [Report a vulnerability privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

Use short invented examples. Keep keys, logs, settings and private subtitles out of posts.
