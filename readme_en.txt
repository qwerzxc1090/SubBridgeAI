SubBridgeAI User Guide — English
Public beta v0.1.0-beta.9 | 2026-12-30 | 안김 소프트 (Angim Soft)
한국어: readme.txt
Illustrated guide and FAQ  https://github.com/qwerzxc1090/SubBridgeAI/blob/main/guide/en.md

AI translation requires your own API key and may incur additional charges.
Editing and merging existing subtitles are free and require no key.

New in beta.9
- Recover line breaks and formatting locally when possible. Retry only unresolved
  cues within limits. Keep the previous valid result if a review fails. Extra requests
  may incur charges.
- Preview active terms and matching cues. Recheck unresolved terms and review
  Russian name inflections and punctuation against the source.
- Press F4 to see why a cue was flagged and highlight excess characters. The log
  groups cue numbers by issue. Review outstanding issues before merging.
- Open [T Token guide] to compare the selected range and stages. Scores closer to
  5 indicate better token efficiency. Check actual usage with your API provider.

Choosing a download and interface language
- Choose a download ending in -en.zip or -en.exe to start in English.
  The other edition starts in Korean. Both have the same features.
- Click the language link at the top right or press F2 and open Language.
  Select English, Korean or Use Windows language and click OK.
  In Korean, click English at the top right, select English, then click 확인.
  The change applies immediately. Cancel keeps your previous setting.
- The Windows option uses Korean for a Korean display language and English
  otherwise. Restart after changing the Windows display language.
- Each edition remembers its own interface language. Other preferences,
  stored keys and glossaries are shared under the same Windows account.
  Close one edition before opening the other.
- The target next to AI model determines the translation language.
  Changing the interface leaves subtitles and the actual AI prompt intact.
  Previously recorded logs and legacy CSV headers keep their original text.

AI translation and models
- Claude Sonnet 5.6, Claude Opus 5.6 and Claude Haiku 5.5 are available.
  Open [F2 → Security] to add your Claude key. See section 3 for setup and
  section 6 for model combinations.
- The main model handles all stages by default. You can choose Gemini, GPT
  and Claude by stage. Each active provider requires a key and consent.
- Saved Gemini 4 Argon choices move to paid-only Carbon. Check prices first.
- To update, save your work, close the app and run the new copy from a fresh
  folder. The same Windows user keeps their settings and glossary.

Translation and review
- Choose one to three translation stages. Two stages are enabled by default.
- Requests include the active glossary and matches for each subtitle.
  Optional glossary review in F2 uses the final model for up to one extra pass
  on subtitles with unresolved Standard or Strict terms. It is off by default.
- The previous result is kept if a later pass loses a confirmed Standard
  or Strict term or breaks the subtitle format.
- Extra passes can increase processing time and API costs.

1. About SubBridgeAI

SubBridgeAI is a Windows app for comparing and editing SRT subtitles and their
translations, then saving a new SRT with the original timecodes. You can translate
inside the app with your own Gemini, OpenAI or Claude API key. Opening, editing,
extracting, and merging SRT/TXT files can also be used without AI.

Click ? in the app to open the guide in your selected interface language.

Practice without an API key
The example is an original, fictional conversation between two fans on their way to a BTS concert. It contains no interview excerpts or lyrics.
Save these two cues as sample.srt in UTF-8.

1
00:00:01,000 --> 00:00:03,000
방탄소년단 콘서트는 처음이에요?

2
00:00:04,000 --> 00:00:06,000
네. 어젯밤부터 짐을 쌌어요.

Save these two lines as sample.txt in UTF-8.

Is this your first BTS concert?
Yes. I started packing last night.

Open sample.srt with [Open file] and sample.txt with [Open translated TXT]. Check both rows,
then press Ctrl+S and save as sample-en.srt. Expect the original times and two English lines.

2. Download and launch the public beta

Official repository: https://github.com/qwerzxc1090/SubBridgeAI
Official downloads: https://github.com/qwerzxc1090/SubBridgeAI/releases

- Target environment: Windows 10/11 x64. Behavior may vary during the beta.
- No installer or separate Python installation is required.
- If you download a portable ZIP, extract all files before launching the EXE.
- The package contains the EXE, readme.txt, readme_en.txt, and the license,
  privacy, and third-party component notices.
- A checksum file ending in .sha256 is provided for the ZIP and EXE. In
  PowerShell, calculate the hash and compare it with the checksum file:

  Get-FileHash .\downloaded-file.zip -Algorithm SHA256

- This public beta is not code signed. Windows may show an unknown publisher or
  SmartScreen warning. Verify the official download source and SHA-256 checksum.
  A checksum verifies file equality. It does not authenticate the publisher.
  Do not disable security software or run files of unknown origin.

3. First launch and API keys

Read the terms shown by the app. To use AI translation, press F2 or click
[Settings], then enter a key for your chosen provider on the [Security] tab. Read the external API transmission notice before translating.

The distribution does not include a shared developer API key. Your provider
account controls key issuance, charges, quotas, and model access.
Use [Gemini API key] for Gemini and [ChatGPT API key] for OpenAI.
Create keys at https://aistudio.google.com/api-keys or https://platform.openai.com/api-keys
Check usage at https://aistudio.google.com/usage or https://platform.openai.com/usage
ChatGPT subscriptions and API usage are billed separately.

Claude key setup
1) Open [F2 → Security → Claude API key → Get key] and sign in to Anthropic.
   https://platform.claude.com/keys/api-keys
2) Choose Create key and, if asked, Somewhere else. Set a name and expiration.
   Select yourself (you) under Linked account and one workspace under Scope.
   Organization-wide keys are not supported by the app.
3) Copy the key when shown. The full key is shown only once. Paste it into
   [Claude API key], select retention and press [OK]. Use [Show]
   and [Hide] in private. Review the notice before the first transfer
   to each provider. Do not put keys in posts, subtitles, logs or screenshots.
4) Check costs, API credits and access for your workspace.
   Key guide   https://platform.claude.com/docs/en/get-api-key
   Usage       https://platform.claude.com/spending/api-usage
   Billing     https://platform.claude.com/spending/billing
   Pricing     https://platform.claude.com/docs/en/about-claude/pricing

Gemini 4 Argon changes
Since December 15, 2026, new projects cannot call Argon. Existing requests
route to Carbon at Carbon rates. Carbon has no free tier and thinking tokens
are billable. This version migrates saved main, custom and per-stage choices
to Carbon, removes duplicates and notifies affected users once. Historical
translations and statistics retain their original model names.
   https://aistudio.google.com/docs/models/gemini-4-argon
   https://aistudio.google.com/docs/pricing#gemini-4-carbon

Choose a key retention mode:
- [Clear after one use]: removed from memory when the
  translation job ends.
- [This session only]: retained while the app is running.
- [Time limit]: removed after the selected period. Expiration is
  deferred until a running translation completes, fails, or stops.
- [Encrypt on this PC]: saved with Windows DPAPI
  for reuse by the same Windows user. This is not a key transfer mechanism.

Keys can be removed per provider or all at once on the Security tab. Removing a
key from the app does not revoke it at the provider. If exposure is suspected,
revoke the key in the provider console and issue a replacement.

4. Create a translated SRT with AI

1) Click [Open file] to load the original SRT.
   The table shows index/timecode, original text, and translated text.
2) Select [AI model], the target language and a translation mode.
   [Fast] translates once. [Precise], the default, adds an accuracy review.
   [Best quality] adds a third pass for spoken style and subtitle length.
   More stages can increase processing time and API usage.
3) Select the subtitles to translate:
   - Range: turn off [Translate all] and enter a range such as 1-10
     or a list such as 1,3,5. Up to 50 subtitles can be selected in this mode.
   - All/remaining: turn on [Translate all] and enter a starting subtitle number.
     The app processes that subtitle through the end of the file.
4) Click [Translate] or press Ctrl+Enter.
   The app completes all stages for each batch before moving on. The default
   batch size is 30. Input limits and selection gaps can produce smaller batches.
   Only results with matching subtitle IDs are applied.
5) Read the results. Double-click a translation cell to make corrections.
6) Click [Merge] or press Ctrl+S to save a new SRT.
   To keep edits made in the table, complete the merge/save operation.
   If text is missing or damaged, [Review cues] opens the first problem.
   [Save as is] puts <빈줄> on blank lines and keeps existing translations,
   source length markers, cue IDs and timings. [Cancel] or Esc returns to
   the editor. Saving never starts an AI request.

A stop request in the progress window may not immediately end an API request
already in progress. Check completed results before resuming from the required
range. Translating completed subtitles again may incur additional API charges.

5. Use a translation prepared in another tool

1) Open the original SRT.
2) Use [Extract TXT] to save the source text as TXT and translate it.
3) Click [Open translated TXT] to load the translated text.
4) Check alignment against the original subtitles, then use [Merge] to save.

Keep one TXT line per original subtitle, in the same order. Combining or splitting
lines can misalign later subtitles. If the app warns about a count mismatch,
correct the file so the counts match before merging.

6. Models, languages, and glossary

Gemini: Gemini 4 Hydrogen, Gemini 4 Neon, Gemini 4 Carbon,
Gemini 3.8 Flash, Gemini 3.5 Flash-Lite, Gemini 3.1 Pro Preview
GPT: GPT-6.2 Sol, GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.1 Terra, GPT-6 Sol, GPT-6 Luna
Claude: Claude Sonnet 5.6, Claude Opus 5.6, Claude Haiku 5.5

A listed model may still be unavailable because of account, region, billing, or
provider policy. Up to 10 target languages are shown for the selected model;
Korean, Russian, and English are always included. The extraction language code
controls the TXT filename. The AI target language controls the translation.

Use the [Show] filter to select Recommended
(default), All, or Custom. Recommended shows Gemini 4 Hydrogen, 4 Neon, and 3.5 Flash-Lite,
GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna, plus all three Claude models.
Recommended shows nine models. All shows 15.
- Claude Sonnet 5.6 (claude-sonnet-5-6) for everyday translation and review
- Claude Opus 5.6 (claude-opus-5-6) for specialist review and precision
- Claude Haiku 5.5 (claude-haiku-5-5) for quick drafts and bulk work
The app sets Claude effort to low. Thinking counts toward the output limit.
In Custom mode, click [Pick models…], choose
at least one model, and apply. The mode and custom list are saved for the next launch.
If the selected model becomes hidden, the first visible model from the same provider
is selected, or the first model in the list if that provider has no visible models.
You can also edit the visibility mode and custom list in F2 Settings > [Models].
Click [OK] or press Ctrl+S to save and update the main list. Cancel discards edits.

Hover over ? to the right of the translation language selector to see the selected model's supported reasoning
levels and their uses. The current applied level is described only in the ? help.
The model selection list does not show reasoning information.
Reasoning levels cannot be changed in the app.

Token guide
Open [T Token guide] at the top of the main window to check your current range
and settings. Hover over a T to see how that control affects token use.
For the same subtitles and model, higher scores mean fewer tokens. Fast scores
5/5, Precise 3/5 and Best quality 1/5. Scores of 4/5 and 2/5 illustrate Fast
and Precise with a glossary recheck for some cues. No extra tokens are used
for a recheck if no cues need it. Extra requests still add tokens at 1/5.
Scores are relative guidance, not measured counts, prices or quality ratings.
We recommend GPT for its balance of subtitle translation performance and token
efficiency. Results vary by language and model. Turn off [Translate all] and try
a short range like 1-5 first. A blank range targets the whole file. Opening the
guide and editing manually use no AI tokens.

Translation stages and models
By default, every stage follows the main model. Open [Stage settings] or
F2 > [Stages] and enable [Choose a different model for each stage] to choose models
by stage. Changing the main model affects only linked stages. If the visibility
list hides the main model, confirm the replacement before sending data.
Each active provider requires a key and transfer consent. A single-use key
covers the entire job, including reviews and retries. Only active stages
need keys. The app checks all of them before sending a request. A failure
never switches to another provider or model.

Examples for [Best quality] (translation → accuracy review → subtitle editing)
A   Claude Sonnet 5.6  → Claude Sonnet 5.6 → Claude Opus 5.6
B   GPT-6.2 Sol        → Claude Sonnet 5.6 → GPT-6.3 Astra
C   Gemini 4 Hydrogen  → Claude Sonnet 5.6 → Claude Opus 5.6
Turn off per-stage selection to return to the main model. Check each stage
in [Preview prompt]. A failed review leaves the previous valid result intact.

Glossary
Press F3, select a language and template, enter the source and target terms,
and click [Add / Update].
- [Flexible] allows alternatives that fit the context.
- [Standard], the default, allows grammatical changes. Russian forms such as
  Анны for Анна are recognized. Use F4 to check uncertain forms and homonyms.
- [Strict] requires exact spelling, including case and spaces, as in BTS.

Click a cell in [Strength] once and choose a level for that term only.
[Use default] follows the template default. For example, Default (Standard) means
the term currently inherits Standard. Changing the default affects only
inherited terms. Hover over a level to see its description.
To change several terms, select them with Ctrl or Shift and use [Strength]
below the list or the right-click menu. Save with [OK] or Ctrl+S.
[Cancel] discards changes. You can import older nine-column CSV files.
The eleven-column export includes both template and individual levels.

[Preview prompt] shows the active glossary, matches by cue, estimated term
counts per request and instructions for each stage. Large requests may be
split. If the glossary still does not fit, relevant entries take priority.
The log shows the number of omitted entries and the reason.
Optional glossary review uses the last active model for up to one extra
pass on subtitles with unresolved terms. Additional API charges may apply.

7. Review and editing

Response format, line breaks and retries
If an AI response is damaged, the app first checks entries with a clear
cue ID and complete text. It fixes simple line wraps and misplaced commas
locally at no cost. It leaves unclear speaker changes and captions for review.

The same model may retry each failed cue once per translation, review or
polish stage. If several cues fail, the app can retry them in smaller groups.
For example, if it cannot read the first 30 cues, it retries three groups
of 10. Extra API costs depend on the number and size of these requests.
Glossary rechecks do not trigger retries. If a retry fails, the app keeps
your edits or the last usable translation.

The limit is three extra requests per original batch. The limit for a job
is 10% of selected cues rounded up, with a minimum allowance of three.
Retries stop after three consecutive retry requests recover no cues.
Connection retries, input size splits, selected stages and glossary
rechecks are separate. The activity log lists the number of extra requests,
the number of cues recovered and any IDs still missing.

Line length and names
Review and polish requests include the line number, length, limit and excess
for each line that runs long. The app compares clearly identified names,
roles and companies within the same file, language and glossary template.
Manual edits and repeated spellings can guide later translations. Press F4
and open [Compare translation stages] to see related IDs and both spellings.
These checks leave your translation and glossary unchanged.

- Double-click a translation cell: apply with Enter or by clicking elsewhere.
  cancel the edit with Esc.
- Ctrl+F: search original and translated text. Use Find or Enter for the next hit.
- The first pass already aims for your line limit while keeping the meaning.
  Length alone never triggers a paid recheck. Connected dialogue keeps the
  original timings and cue count.
- Russian translations retain the source punctuation, including distinctions
  between “...”, “…” and combinations like “…?” and “?..”. It fixes clear errors and unwanted
  final periods. It leaves manual edits untouched.
- F4 moves through glossary, punctuation, length, missing text and failed stage warnings.
  You can also select a flagged cue to see why it needs review at the bottom.
  For long lines, check the line number and the extra characters highlighted
  in red. For inconsistent names, compare the spellings and related cue ID.
  Scroll the details if there is more to read.
  The activity log groups cue counts and IDs by reason. Each cue counts once
  toward the total and appears in each relevant category.
- Right-click a row and choose [Compare translation stages] to compare stages and
  check outstanding issues. Click [Apply] to restore a result. Ctrl+Z undoes
  the change and Ctrl+Y reapplies it. History lasts for the current file
  session. The exported SRT contains only the applied text.
- The default length warning applies when an individual displayed translation
  line exceeds 45 characters. In the review settings, enable/disable this warning
  and choose a threshold from 10 to 200 characters.
- Review <Empty>, replacement characters, and length warnings against
  the source text and correct them as needed.
- Original subtitle text over 200 characters is skipped by AI translation and
  marked [Over 200 characters].
  Replace these markers manually before merging. The stored markers use
  the original Korean form for compatibility.
- Enable [Activity log] to view progress and errors in the log window.
- AI output can be incorrect or incomplete. Review it before publication.

8. Keyboard shortcuts

F2                 Settings
F3                 Glossary settings
F4                 Next review item
Ctrl+Enter         AI translation
Ctrl+S             Merge and save SRT
Ctrl+F             Search
Ctrl+Z / Ctrl+Y    Undo / Redo
Up/Down, PgUp/PgDn Navigate the subtitle table

9. Files, settings, and privacy

Extracted filenames may include a language code. Merged AI translations may
include the target language and a model suffix. You can change the filename in
the save dialog. Keep the original file and save your work under a new name.

Settings, glossary, logs, and related local data are stored in:
%LOCALAPPDATA%\안김 소프트\SubBridgeAI

The actual folder name uses Korean characters: 안김 소프트. Moving the EXE to
another folder preserves settings for the same Windows user. Copying only the
EXE to another PC does not transfer settings or keys. To remove local data,
close the app and delete this user-data folder. Back up settings or glossary
data you want to keep to a safe location under your control first.

Each active provider (Google, OpenAI or Anthropic) receives subtitles, instructions,
the full active target-language glossary and term strengths. Even unused
entries are included, which may increase input costs. The app asks once
per provider for consent to this expanded scope. Context may include source
text and translations for up to five cues on either side, timing gaps, output
from another model and review findings. Relevant names, titles and their
translations, including manual edits, may also come from more distant
cues in the same file. Only send authorized content.
Claude Opus 5.6 requires 30-day retention unless your organization qualifies
for zero data retention. See https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
The app does not automatically send feedback or usage telemetry to the developer.
See the included PRIVACY.md and the provider's policies for details.

10. Manual updates

1) Check the official GitHub Releases page for a new version and its changes.
2) Save your work and close the app.
3) Download the new ZIP, verify its checksum, and extract it into a separate folder.
4) Launch the new EXE and confirm its version and your existing settings.

Automatic downloading and replacement are not provided. Settings remain in the
same Windows user's data folder. Before reverting to an older version, back up
current settings and check compatibility with that version.

11. Troubleshooting and feedback

- Missing Claude field? Check your version. The beta.6 EXE has no Claude support.
- The app does not retry authentication or billing failures. Check the key,
  workspace, credits and spending limits. Overload and timeout retries are limited.
- For output limits, completed valid cues are kept. Review the remaining IDs.

- Model unavailable/403: check the correct provider key, model access, and billing.
- 429/quota exceeded: check rate limits, usage, and balance in the provider console.
- Network error: check connectivity and resume after the completed range.
- Check missing cues before saving. A TXT count mismatch triggers a separate warning.
- Misaligned TXT: restore the original subtitle count and line order.
- Incorrect AI output: edit the translation cell and merge/save again.

Questions, ideas, feedback and tips  https://github.com/qwerzxc1090/SubBridgeAI/discussions/1
For reproducible bugs, click [Beta feedback] (Beta feedback) or visit the following page.
https://github.com/qwerzxc1090/SubBridgeAI/issues/new/choose

Include steps to reproduce and the symptoms. Add app and Windows versions if known. Do not attach API keys, settings.json, private subtitles,
translations, or logs containing personal paths. Report security issues privately:
https://github.com/qwerzxc1090/SubBridgeAI/security/advisories/new

12. Terms of use

SubBridgeAI is Freeware provided by 안김 소프트 (Angim Soft). See the included
LICENSE and EULA.md for permitted uses and restrictions, and THIRD_PARTY_NOTICES.md
for component notices. You are responsible for API charges and reviewing results.

Copyright © 2026 안김 소프트. All rights reserved.
