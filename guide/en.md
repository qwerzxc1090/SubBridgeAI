# SubBridgeAI user guide

[English home](../README.en.md) · [한국어](ko.md) · **v0.1.0-beta.9** · 2026-12-30

[Download](#download) · [Work offline](#work-offline) · [API keys](#api-keys) · [Models](#models) · [Translation modes](#translation-modes) · [Glossary](#glossary) · [Review and save](#review-and-save) · [Costs](#costs-and-privacy) · [FAQ](#faq)

[Interface language](#interface-language) · [Set up a Claude key](#set-up-a-claude-key) · [Compare 15 models](#choosing-a-model) · [Combine models across stages](#combine-models-across-stages) · [Update](#update)

## Download

**AI translation requires your own API key and may incur additional charges.** Editing, extracting and merging existing subtitles need no key.

SubBridgeAI is a free Windows 10/11 x64 subtitle editor with an English or Korean interface. No installer, Python or GitHub account is needed. **Choose one download.**

| File | How to use it |
| --- | --- |
| [Portable ZIP · recommended](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) | Right-click → **Extract All** → run the EXE. Includes both manuals, license, terms, privacy, security and third-party notices. |
| [Standalone EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe) | Save it in a folder of your choice. Verify the file, then double-click it. |
| [Manuals only](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip) | Extract and open `readme_en.txt` or `readme.txt`. No app included. |

On the [release page](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9), expand **Assets**. Files ending in `.sha256` are checksums. **Source code** and **Code → Download ZIP** contain public documentation only. The app is proprietary [freeware](../LICENSE).

### Interface language

The **-en** downloads above start in English. The [Korean ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.zip) and [Korean EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64.exe) start in Korean. They offer the same tools.

1. Click the language link in the upper right or press **F2 → Language**. From Korean, click **English**.
2. Select **English**, **한국어** (Korean) or **Use Windows language**. The Windows option uses Korean for a Korean display language and English otherwise.
3. Click **OK** (**확인** in Korean) to switch immediately and keep your work, or **Cancel** to leave it unchanged.

Choose the **translation target** beside **AI model**. The interface language is independent of that choice. Each edition remembers its menu language. Both use the same glossary, key settings and model choices for your Windows account. Close one before running the other. Windows file dialogs and Yes/No buttons may follow your system language. The prompt preview shows the actual instructions, which can include Korean.

![Language settings with English, Korean and Windows options](images/en/language.png)

### Verify your file

1. Open the matching checksum for the [portable ZIP](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip.sha256), [EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe.sha256) or [manuals](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip.sha256).
2. Open PowerShell in the download folder. Run **only the line for your file**. Adjust the name if your browser renamed it.

```powershell
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe" -Algorithm SHA256
Get-FileHash ".\SubBridgeAI-v0.1.0-beta.9-user-guides-ko-en.zip" -Algorithm SHA256
```

3. Compare all 64 characters of **Hash** with the first 64 characters in the matching checksum file. Check a ZIP before extracting it. If they differ, stop and download again from the official release.

This beta is unsigned. Windows may warn that the publisher is unknown or that the app has limited reputation. A matching hash verifies that the file matches the published download. It cannot establish the publisher's identity or guarantee safety. Keep security protections enabled. If the source is uncertain or malware is detected, stop and [report it privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new).

[Microsoft SmartScreen guidance](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Work offline

Read the terms on first launch and continue if you agree. Open a timed SRT file with **Open file**. A plain TXT source has no timecodes. You can do all of the following without an API key.

- **Translate by hand.** Double-click a cell in the right-hand translation column. Press Enter to apply or Esc to cancel.
- **Use another translation tool.** Choose **Extract TXT** to export the source as TXT. Keep one line per subtitle in the same order. Use `<br/>` for a line break within one subtitle. Import the translation with **Open translated TXT** (Open translated TXT).
- Continue to [Review and save](#review-and-save). You can skip AI translation.

<details>
<summary>Try merging two example subtitles</summary>

The example is an original, fictional conversation between two fans on their way to a BTS concert. It contains no interview excerpts or lyrics.

In Notepad, save the following as `sample.srt` using UTF-8 and the **All files** type.

```text
1
00:00:01,000 --> 00:00:03,000
방탄소년단 콘서트는 처음이에요?

2
00:00:04,000 --> 00:00:06,000
네. 어젯밤부터 짐을 쌌어요.
```

Save these two lines as `sample.txt` in UTF-8.

```text
Is this your first BTS concert?
Yes. I started packing last night.
```

Open the SRT with **Open file**, then the TXT with **Open translated TXT**. Check both rows and press Ctrl+S to save `sample-en.srt`. It should have the original times and the two English lines.

</details>

![SubBridgeAI with sample data. Timecodes are on the left, Korean source in the middle and sample English translations on the right.](images/en/main.png)

*Screenshots use original fictional dialogue between two BTS fans and simulated responses. The text and timings do not measure API quality or speed.*

## API keys

**Only AI translation requires a key.** Start with one provider. Keep keys out of posts, chat and screenshots.

### Google Gemini

1. Sign in to [Google AI Studio](https://aistudio.google.com/api-keys). Check availability and terms for your region.
2. Select **Create API key** and choose or create a project. If your project is missing, check **Projects**, import the project if needed and confirm access.
3. Copy the key into **F2 → Security → Gemini API key**. [Google key guide](https://aistudio.google.com/docs/api-key)

### OpenAI

1. Sign in to [OpenAI Platform](https://platform.openai.com/api-keys). Check the organization and project.
2. Choose **Create new secret key** and copy the key when it appears. You can only see the full secret at creation.
3. Paste it into **F2 → Security → ChatGPT API key**. This field takes an OpenAI API key. [OpenAI key guide](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key)

### Set up a Claude key

1. Sign in to the [Anthropic Console](https://platform.claude.com/keys/api-keys). **F2 → Security → Claude API key → Get key** opens the same page.
2. Choose **Create key**. If asked how to connect, choose **Somewhere else**. Name the key, set an expiration and select yourself (you) under **Linked account**.
3. Select **one workspace** under **Scope**. The app does not support organization-wide keys. If the button is disabled, check your role with the administrator. [Key creation guide](https://platform.claude.com/docs/en/get-api-key)
4. Copy the full key when it appears. It is shown only once. Paste it into **Claude API key**, select **Keep key** and click **OK**. Use **Hide** before sharing your screen.
5. Review [usage](https://platform.claude.com/spending/api-usage), [billing and credits](https://platform.claude.com/spending/billing) and [prices](https://platform.claude.com/docs/en/about-claude/pricing). The API may incur charges. Read each provider's first-use notice and proceed only if you agree to the transfer.

<details>
<summary>See the three key fields in F2 Security</summary>

![F2 Security tab showing three empty fields, retention choices and buttons for obtaining and deleting keys](images/en/dev-security.png)

</details>

### Save or remove a key

Manage each provider’s key separately. Under **Keep key**, try **This session only** and click **OK**. **Clear after one use** clears the key after one job, including all its stages and retries. **Time limit** postpones expiry during an active job. **Encrypt on this PC** uses Windows DPAPI to encrypt the key for the current Windows account.

To delete keys, use the provider's delete button or **Delete all API keys**, then confirm the settings. Revoke a leaked key at the provider immediately and replace it.

## Models

1. Load the source SRT first. Select **AI model** and the target language to its right. The language beside **Extract TXT** affects the exported TXT filename.
2. In **Show → Recommended**, choose a model your account can access. Start with one main model for all stages.
3. Choose **All** or **Custom** to change the list. You can also edit it in **F2 → Models**.

### Choosing a model

A new profile starts with **Gemini 4 Hydrogen**. Existing profiles keep their saved main model, with the Argon change below. Use **F2 → Models** to switch between Recommended (9), All (15) and Custom.

| Provider | Three recommended models | Additional choices in All |
| --- | --- | --- |
| Gemini | Gemini 4 Hydrogen, Gemini 4 Neon, Gemini 3.5 Flash-Lite | Gemini 4 Carbon, Gemini 3.8 Flash, Gemini 3.1 Pro Preview |
| OpenAI | GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Sol |
| Anthropic | Claude Sonnet 5.6, Claude Opus 5.6, Claude Haiku 5.5 | None |

- **Claude Sonnet 5.6** (`claude-sonnet-5-6`) for everyday dialogue and accuracy checks.
- **Claude Opus 5.6** (`claude-opus-5-6`) for specialist terminology and detailed subtitle review.
- **Claude Haiku 5.5** (`claude-haiku-5-5`) for quick drafts and bulk translation.

The app uses `low` effort for all three Claude models. Hover over **?** beside the target language for details. Access depends on your account and workspace. [Anthropic model list](https://platform.claude.com/docs/en/models/overview)

**If you used Gemini 4 Argon** · Under [Google’s policy](https://aistudio.google.com/docs/models/gemini-4-argon), new projects cannot call Argon as of December 15, 2026. Existing requests route to Carbon. [Carbon has no free tier and thinking tokens are billed.](https://aistudio.google.com/docs/pricing#gemini-4-carbon) [Deprecation notice](https://aistudio.google.com/docs/deprecations)

Since beta.7 the app replaces `gemini-4-argon` with `gemini-4-carbon` in saved main, custom and per-stage choices. It removes duplicates and notifies affected users once. Past translations and statistics keep their original names. **Check the actual model and price for each stage before translating.**

<details>
<summary>See the main window with Claude selected and the F2 model list</summary>

![Main window with Claude Sonnet 5.6 selected and sample subtitles](images/en/dev-main.png)

![F2 Models with Recommended selected and three models checked for each provider](images/en/dev-models.png)

</details>

## Translation modes

| Mode | What it does |
| --- | --- |
| 1 · Fast | One pass translates using the surrounding dialogue. |
| 2 · Precise **(default)** | Two passes add a check for meaning, omissions, numbers and grammar. |
| 3 · Best quality | Three passes include a final edit for dialogue, punctuation and length. |

By default all stages use the main model. In **F2 → Stages**, enable **Choose a different model for each stage** to mix models or providers. **Use main model** follows changes to the main model.

![Claude settings with Sonnet 5.6 for translation, Sonnet 5.6 for review and Opus 5.6 for editing.](images/en/stages.png)

- To try a **range**, turn off **Translate all**. Enter subtitle numbers such as `1-3` or `1,3,5` under **Range**. Select at most 50 subtitles at once.
- For **the rest of the file**, enable **Translate all** and enter one starting number. Repeating a range can incur more charges.
- Check **Preview prompt** for instructions and terms. Press **Translate** or Ctrl+Enter, review the data transfer notice and continue if you agree. A request already sent may finish even after you stop the job.

### Token guide

Open **T Token guide** in the main window to see the range, stages and number of active terms and styles. Hover over a **T** marker for an explanation. Enabling automatic rechecks adds no request when there are no terms to recheck.

| Efficiency | Examples for the same subtitles and model |
| --- | --- |
| 5/5 | Fast |
| 4/5 | Fast with a term recheck for some cues |
| 3/5 | Precise |
| 2/5 | Precise with a term recheck for some cues |
| 1/5 | Best quality |

A higher score means fewer tokens for comparable work. Scores are illustrative, not measured counts, prices or quality ratings. The developer recommends GPT for its balance of subtitle translation performance and token efficiency. Results and charges vary with the model, language and length.

To try a short section, clear **Translate all** and enter `1-3`. A blank range targets the whole file. Manual edits use no AI tokens. **Retranslate this line** sends a new request using the selected stages.

<details>
<summary>See current settings and compare scores</summary>

![Token guide showing the three-stage mode and the five-point comparison](images/en/token-guide.png)

</details>

### Combine models across stages

To try the combinations below, open **F2 → Stages**, choose **Best quality** (three stages) and enable **Choose a different model for each stage**. Check the **Model in use** column and press **OK**.

| Example | 1. Translation | 2. Accuracy review | 3. Subtitle editing |
| --- | --- | --- | --- |
| A · Claude only | Claude Sonnet 5.6 | Claude Sonnet 5.6 | Claude Opus 5.6 |
| B · GPT and Claude | GPT-6.2 Sol | Claude Sonnet 5.6 | GPT-6.3 Astra |
| C · Gemini and Claude | Gemini 4 Hydrogen | Claude Sonnet 5.6 | Claude Opus 5.6 |

![Three-provider example with GPT-6.2 Sol translating, Claude Sonnet 5.6 reviewing and Gemini 4 Hydrogen editing](images/en/dev-mixed.png)

- The example above needs a key and transfer consent for each of the three providers. Two-stage mode skips providers used only in stage three. Turn off per-stage selection to use the main model throughout.
- Check models and terms in **Preview prompt**. Later providers may receive surrounding subtitles, earlier translations and review findings. Opus 5.6 requires 30-day retention unless your organization qualifies for zero data retention. [Data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- **Recheck unresolved glossary issues automatically** checks only affected cues once more at most, using the last active model. This can add time and cost.
- The app does not switch models on failure. Check credentials and credits for authentication or billing errors. Retries are limited for rate limits, overload and timeouts. The app rejects output cut short by the token limit. Try a smaller range. [Official error guide](https://platform.claude.com/docs/en/api/errors)
- If review fails, the last valid result stays in place. Right-click the row, select **Compare translation stages** and choose **Apply** to restore a version.

## Glossary

Press **F3**. Select a language and template. Enter the original and translated terms, then choose **Add / Update**. Click a dropdown in the **Strength** column once to set a rule for that term.

- **Flexible** allows context-dependent alternatives.
- **Standard** allows grammatical changes. Recognized Russian inflections such as `Анна` → `Анны` are accepted. Review uncertain forms in context.
- **Strict** checks exact spelling, capitalization and spaces. If a later pass breaks a previously correct spelling such as `BTS`, the app retains the earlier text.
- **Use default** follows the template. `Default (Standard)` means the inherited level is currently Standard. Explicit overrides stay unchanged when you edit the default.

![Glossary dropdown set to Strict to preserve BTS for 방탄소년단.](images/en/glossary.png)

Select several terms with Ctrl or Shift and use **Strength** below the list or the right-click menu for a bulk change. A dropdown in the list edits just its own term. Save with **OK** or Ctrl+S in Settings. **Cancel** cancels edits. The app reads older nine-column CSV files. Eleven-column exports include template and individual levels.

**F2 → Stages → Recheck unresolved glossary issues automatically** is off by default. If enabled, the last model checks only subtitles with unresolved Standard or Strict terms, at most once more. Flexible or uncertain matches alone do not trigger another pass.

Use **Preview prompt** to see the active glossary, matching terms and instructions. By default, requests include the full active glossary. Near the input limit, the app splits the range. If the full list still does not fit, it prioritizes relevant terms. The **Activity log** shows how many were excluded and why.

## Review and save

1. Use **F4** to reach the next warning. Review orange rows for length, glossary, missing text and failed stages. Use Ctrl+F to search both columns.
2. Right-click a row → **Compare translation stages** → **Apply**. Ctrl+Z/Y undoes or redoes the change. Read the warnings even if a failed stage left an earlier translation in place.
3. Double-click translations to make corrections. Fill every translation cell, then click **Merge** or press Ctrl+S in the main window to save under a new name. The SRT contains the current translation and original timing, without stage history.
4. Save before opening another source and check that the associated TXT belongs to the new file.

<details>
<summary>See per-stage results and restore buttons</summary>

![Compare and apply a Sonnet translation and review or an Opus edit for one sample cue](images/en/dev-compare.png)

</details>

### Review flags and missing translations

![Cue 5 selected with a prompt to review a plural form below the list](images/en/dev-main.png)

- **Press F4 or select a row** to read the reason below the list. In cue 5, `battery` becomes `six batteries`. Keep the plural if it fits the context. For long lines, the panel shows the line number and highlights the extra characters.
- **Activity log** groups cue numbers by reason. A cue can appear in several categories but counts only once in the total.
- **Blank or broken lines.** SubBridgeAI retains valid results and tries to repair formatting and line breaks locally first. Each unresolved cue may be retried once per translation, review or refinement stage with the same model. Multiple cues can be retried in groups. Extra requests may cost more. Automatic glossary rechecks do not use this retry.
- **Russian subtitles.** Checks distinguish `…?` from `?..` and `…` from `...`. Clear changes are restored. Inspect ambiguous cases and compare name variants against the linked cue numbers.
- **Before merging**, check any missing text or formatting warnings. You can cancel the save and make corrections before exporting the final subtitles.

## Costs and privacy

The program is free. [OpenAI bills API usage separately from ChatGPT](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform). Cost depends on the model, input, output, stages, glossary review and retries. One stage can involve several requests.

- **Gemini** · [Usage](https://aistudio.google.com/usage) · [Billing](https://aistudio.google.com/billing) · [Prices](https://aistudio.google.com/docs/pricing) · [Billing guide](https://aistudio.google.com/docs/billing)
- **OpenAI** · [Usage](https://platform.openai.com/usage) · [Billing](https://platform.openai.com/settings/organization/billing/overview) · [Prices](https://developers.openai.com/api/docs/pricing) · [Permissions and reporting delays](https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs)
- **Claude** · [Usage](https://platform.claude.com/spending/api-usage) · [Billing and credits](https://platform.claude.com/spending/billing) · [Prices](https://platform.claude.com/docs/en/about-claude/pricing) · [Retention policy](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)

Check the correct organization, project and date range. Requests can include the active glossary, instructions, up to five source cues and available translations on each side, previous results and reasons for review. Selected names and their translations from elsewhere in the same file may also be included. A later provider can receive earlier outputs. Only send material you are authorized to share. [Privacy notice](../PRIVACY.md)

## Update

There is no automatic updater. Save and close the app. Choose the new file from [Releases](https://github.com/qwerzxc1090/SubBridgeAI/releases), [verify it](#verify-your-file) and run it from a fresh folder. Settings and glossary remain under `%LOCALAPPDATA%\안김 소프트\SubBridgeAI` for the same Windows user. Export your glossary and check compatibility before reverting to [v0.1.0-beta.7](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.7).

## FAQ

**Where is Claude?** Claude is available from beta.7. Check the version in the title bar. If you have beta.6 or earlier, [update the app](#update). Load an SRT, select **Show → All** and look for Claude. [Add your key in F2 Security](#set-up-a-claude-key) before translating.

**Do I need three keys for Claude?** One Claude key is enough. Choose Claude as the main model and turn off per-stage selection. If you assign models by stage, check the **Model in use** for every active stage.

**Can I use the app without a key?** Yes. [Try opening and saving two cues](#work-offline). AI translation needs a key for each provider you use.

**Why is the model list disabled?** Open an SRT containing source text first. Select **All** to show all models.

**Why do I get 401, 403 or model not found?** Check provider, key expiry, project permissions, region, billing and model availability. Check for a different review provider under F2 as well.

**What if I get 429 or lose the connection?** Wait for a temporary rate limit to clear. For quota or balance problems, check the provider dashboard. Check completed rows before restarting the remaining range.

**Why can't I save, or why is the translation out of sync?** An empty translation blocks saving. Complete the remaining cells after a partial translation. A TXT count mismatch triggers a warning but may still load. Start correcting at the first shifted line.

**What about unreadable text or long lines?** Keep the original and try a UTF-8 copy. The app skips source subtitles longer than 200 characters during AI translation. Replace placeholders such as `<Empty>` manually. Translation length warnings default to 45 characters per display line. Change this in F2 → Checks.

**Why did the key disappear?** Check key retention. Only encrypted storage persists between launches.

[Search questions](https://github.com/qwerzxc1090/SubBridgeAI/discussions/categories/%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Ask](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) · [Report a vulnerability privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new)

Use short invented examples. Keep keys, logs, settings and private subtitles out of posts.

## Development

[Line recovery, review details and the token guide](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9) are included in the public beta. [Version history](../CHANGELOG.md) · [Download](#download) · [Work offline](#work-offline) · [FAQ](#faq)
