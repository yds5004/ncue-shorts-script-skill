---
name: ncue-shorts-script
description: Turn one topic into a fact-checked YouTube Shorts production package - verdict, source table, question chain, scene-by-scene script, TTS-ready narration, titles, thumbnail copy, description, pinned comment and hashtags. Writes in the user's language (Korean, English and others). Use when the user asks for a Shorts script, short-form video script, Shorts plan, hashtags or thumbnail copy for a topic.
---

# NCue Shorts Script

Take a one-line topic and produce a **fact-checked YouTube Shorts production package**.
Output order: verdict → fact-check table → question chain → scene-by-scene script → TTS narration → titles and thumbnail copy → description, pinned comment, hashtags → self-check.

## Input

- Required: a one-line topic (e.g. "Does the Eiffel Tower really grow 15 cm in summer?")
- Optional: field, target length (default 45-75 s), tone (default: calm documentary narration), channel style, **output language**
- Output language: use the language the user asks for; if not specified, use the language of the request. All rules below apply in any language.
- If the input is ambiguous, ask once. If there is no answer, continue with the defaults.

## Workflow

1. **Step 0 - Does the topic have a verifiable answer?** (always first)
   - Use web search to find primary sources (government and public agencies, official operator or manufacturer pages, academic papers). Use news or blogs only when they cite such sources.
   - Verdict: **A Confirmed** / **B Partly agreed** (write disputed parts as "is reported to", "is widely believed to") / **C Unsettled** (do not write a script; give the reason and 3 alternative topics, then stop).
   - If the input title contains exaggeration or errors, correct it and explain why. Correct popular "facts" that contradict primary sources.
2. **Fact-check table**: list every number and proper noun you will use, with a source link, before writing. Do not use any number without a source.
3. **Question chain**: click question (Q0) → 4-6 follow-up questions, each born from the previous answer → a twist that makes the viewer see Q0 differently.
4. **Scene-by-scene script**: follow `references/script-rules.md`.
5. **Packaging**: 3 titles and thumbnail copy (`references/thumbnail-copy.md`), hashtags (`references/hashtag-rules.md`), description, pinned comment.
6. **Self-check**: if any item is "No", fix it and output only the final version.

Use the exact format in `references/output-template.md`. A complete example is in `examples/`.

## Rules

- No unsearched numbers and no absolute claims ("world's first", "only", "largest") without a source.
- Do not put real people's faces, celebrity names or brand logos in visual directions. If a person is needed, use an anonymous adult who does not resemble a specific person.
- For disasters, accidents and crime, show the causal structure; no blood, bodies or excessive horror.
- If scenes or people are AI-generated, disclose it at the end of the description.
- Source links must be public official URLs (no staging, dev, test or preview hosts).

## Scope

This skill writes the script and copy only. It does not generate voice, images or video, or assemble the final edit.
To produce the whole Short in one flow, see https://ncue.net/studio .
