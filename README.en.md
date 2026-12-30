# SubBridgeAI · AI subtitle translator for Windows

[한국어](README.md) · [User guide](guide/en.md) · [FAQ](guide/en.md#faq) · [Release notes](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9) · [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)

**Translate SRT files with GPT, Gemini or Claude, then review the lines that need attention.** Compare the source and translation side by side, check names against a glossary and save a new SRT with the original timestamps.

**[v0.1.0-beta.9](https://github.com/qwerzxc1090/SubBridgeAI/releases/tag/v0.1.0-beta.9)** · Windows 10/11 x64 · Portable freeware · English and Korean interface

> **AI translation and review require your own API key and may incur additional charges.** You can edit, extract and merge subtitles for free without a key. [Costs and data sharing](guide/en.md#costs-and-privacy)

[![Download English portable ZIP](guide/images/get-en.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) [![Download English EXE](guide/images/get-standalone.svg)](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe)

[English ZIP with both manuals](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.zip) · [Standalone EXE](https://github.com/qwerzxc1090/SubBridgeAI/releases/download/v0.1.0-beta.9/SubBridgeAI-v0.1.0-beta.9-windows-x64-en.exe) · [Verify SHA-256](guide/en.md#verify-your-file) · [Previous versions](https://github.com/qwerzxc1090/SubBridgeAI/releases)

Choose one download. This is an **unsigned beta**. Verify your file, then select **Extract All** for the ZIP and open the EXE. No installer, Python or GitHub account is required. To switch languages, use [F2 → Language](guide/en.md#interface-language).

[![English interface showing Korean source cues, English translations, original timecodes and a glossary check for cue 5](guide/images/en/dev-main.png)](guide/images/en/dev-main.png)

*The sample dialogue is a fictional conversation between two fans on their way to a BTS concert. Translations in these screenshots are simulated for illustration.*

**Press F4 to review a cue.** In cue 5, the glossary term `battery` becomes `six batteries`. Check whether the plural fits the sentence. The panel below the list shows why the cue was flagged, and the activity log groups cue numbers by issue.

## New in beta.9

- **Recover missing translations and line breaks.** SubBridgeAI first tries local repairs, keeps valid cues from incomplete responses and retries only unresolved cues within limits.
- **Review across one to three stages.** Preserve the last valid translation, preview the active glossary, recheck unresolved terms and review Russian names and source punctuation.
- **[Token guide](guide/en.md#token-guide).** Check your range and compare modes on a five-point efficiency scale. Higher scores mean fewer tokens for similar work. AI retries and rechecks may incur charges.

[Full release history](CHANGELOG.md) · [Review and save](guide/en.md#review-and-save)

## Translate your first SRT

1. Click **Open file** and choose an SRT. Choose the output language under **Target** beside **AI model**.
2. Press **F2 → Security** to add your [Gemini](guide/en.md#google-gemini), [OpenAI](guide/en.md#openai) or [Claude](guide/en.md#set-up-a-claude-key) key. Start with one [model](guide/en.md#choosing-a-model) you can access.
3. Press **F3** and add recurring names to the glossary. For example, set `방탄소년단 → BTS` to **Strict** to check capitalization.
4. Clear **Translate all**, enter `1-3` under **Range** and check **Preview prompt**. A blank range targets the whole file. Press **Ctrl+Enter** to translate those cues.
5. Press **F4** to visit flagged cues. Double-click a translation to edit it. Finish the remaining cues, then press **Ctrl+S** to merge and save under a new name.

Already have a translation? [Open a translated TXT and merge two sample cues without a key](guide/en.md#work-offline).

## Choose how much review you need

| Mode | What it does | When to use it |
| --- | --- | --- |
| **1 · Fast** | Translates in context | Draft a short section |
| **2 · Precise** (default) | Checks the draft against the source for omissions, errors, numbers and terms | Review dialogue before editing |
| **3 · Best quality** | Adds a final pass for phrasing and subtitle length | Refine lines for readability |

All stages use the main model by default. Under **F2 → Stages**, you can [assign a different model to each stage](guide/en.md#combine-models-across-stages). For example, translate with GPT, review with Claude and refine with Gemini. Each provider needs its own key and consent. More stages can increase cost. Earlier translations and surrounding cues may be sent to later providers.

### Subtitle proofreading and glossary checks

In the screenshot, cues 5 and 10 are flagged for review. Compare each line with the source before changing it. Right-click a row and choose **Compare translation stages** to see what changed. Click **Apply** to restore a version, or **Ctrl+Z** to undo.

![Comparing three English translations of a fictional Korean fan conversation and verifying the name BTS](guide/images/en/dev-compare.png)

For names that must stay identical across episodes or videos, use **Strict**. Use **Standard** for inflection and **Flexible** when the context matters more than exact wording. Click a **Strength** cell to change one term.

[Optional glossary review](guide/en.md#glossary) sends only unresolved Standard or Strict cues to the final model for up to one extra pass. It is off by default and may add charges. If a later stage fails or breaks a previously correct Strict term, the last valid translation stays in place.

<details>
<summary>See the glossary dropdown and per-stage model settings</summary>

![Strength menu for an individual name](guide/images/en/glossary.png)

![Using GPT, Claude and Gemini in three stages](guide/images/en/dev-mixed.png)

</details>

## Updates and help

- [Update safely](guide/en.md#update) · [Release history](CHANGELOG.md) · [English manual](readme_en.txt)
- If you previously used Argon, check your saved models before translating. The app replaces retired Argon selections with [paid-only Carbon](guide/en.md#models).
- [Ask a question](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80) · [Report a bug](https://github.com/qwerzxc1090/SubBridgeAI/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/qwerzxc1090/SubBridgeAI/discussions/new?category=%EA%B0%9C%EC%84%A0-%EC%9A%94%EC%B2%AD) · [Share feedback](https://github.com/qwerzxc1090/SubBridgeAI/discussions)

English and Korean posts are welcome. Sign in to GitHub to post. Never include keys, client subtitles, logs, screenshots containing private data or settings files. [Report security concerns privately](https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new).

SubBridgeAI is free to use and closed source. GitHub's **Source code** archives contain public documentation. Use the ZIP or EXE above to run the app.

[License](LICENSE) · [Terms](EULA.md) · [Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Share image](guide/images/share.png)
