# NCue Shorts Script — a Claude skill for fact-checked YouTube Shorts scripts

A [Claude](https://claude.ai) skill that turns **one topic into a fact-checked YouTube Shorts production package**. It writes in the language you ask for (Korean, English and more).

```
Input:  Does the Eiffel Tower really grow 15 cm in summer?
Output: Verdict (A/B/C) → fact-check table with source links → question chain → scene-by-scene script
        → TTS-ready narration → 3 titles · thumbnail copy → description · pinned comment · hashtags → self-check
```

> In this example the skill checks the popular claim "it grows 15 cm in summer" against the official source, corrects it, and retitles the video "Why does the top of the Eiffel Tower trace a 15 cm circle every day?". See the full output in [examples/01-eiffel-tower.md](examples/01-eiffel-tower.md).

## Why

When people make Shorts with AI, the most common mistakes are not in the video but in **the facts of the script**. This skill checks primary sources with web search before writing, and stops when a topic has no settled answer.

- **Step 0 verdict**: A Confirmed / B Partly agreed / C Unsettled (suggests 3 alternative topics)
- **Question chain**: each answer raises the next question, so viewers watch to the end
- **Separate TTS narration**: no brackets, symbols or abbreviations, ready for text-to-speech
- **Visual directions**: every scene states the same space, the same subject and the scene's point, ready for image and video generators

## Install

### Claude Code

```bash
git clone https://github.com/yds5004/ncue-shorts-script-skill.git
mkdir -p ~/.claude/skills
cp -r ncue-shorts-script-skill ~/.claude/skills/ncue-shorts-script
```

In a new session, ask something like "Write a Shorts script about: …".

### Claude apps (claude.ai · desktop)

1. Download this repository and zip the folder (`SKILL.md` must be at the top of the folder inside the zip).
2. Upload the zip in the skills settings of the Claude app. The menu location may differ by app version; see the Claude help center.
3. Ask for a "Shorts script", "thumbnail copy" or "hashtags" in a conversation.

> The fact-check step uses web search, so the skill works best with web search enabled.

## Usage

```
Topic: Why don't airplanes collide in the sky?
Field: Aviation
Length: 60 seconds
Language: English
```

## Files

```
SKILL.md                       The skill (workflow and principles)
references/script-rules.md     Script structure, sentence and visual-direction rules
references/thumbnail-copy.md   Thumbnail copy and title rules
references/hashtag-rules.md    Hashtag rules
references/output-template.md  Output format and self-check list
examples/                      Complete output examples
```

## Beyond the script

This skill stops at **the script and copy**. To go on to voice, images, video, subtitles and final assembly in one flow, try
**[NCue Shorts Studio → ncue.net/studio](https://ncue.net/studio)**: topic → script → voice → images → video → export, with a review at every step.

Notes on making Shorts with AI are on the blog **[ncue.net](https://ncue.net)**.

## Notes

- Double-check the facts in a generated script against the sources it lists before publishing.
- Visual directions are designed to exclude real people's faces, celebrity names and brand logos.
- When you publish AI-generated scenes, follow your platform's labeling policy for AI content.

## License

MIT License — free to use, modify and share.

---

**한국어 요약**: 주제 한 줄을 넣으면 사실 확인을 거친 유튜브 쇼츠 대본 · 내레이션 · 제목 · 썸네일 문구 · 해시태그를 만드는 Claude 스킬입니다. 한국어로 요청하면 한국어로 작성합니다. 음성 · 영상까지 자동으로 만들려면 [ncue.net/studio](https://ncue.net/studio)를 이용해 보세요.
