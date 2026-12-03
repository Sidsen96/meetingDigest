---
name: "meetingdigest"
description: "Summarise a meeting transcript (Teams, Loom, Zoom, Meet, VTT/SRT, docx, pasted text) into decisions, action items, open questions and key points, each tied to a speaker and timestamp."
---

# Meeting Digest

Turns a raw meeting transcript into a short, checkable digest. The digest is something the reader can act on and check against the transcript. It is not a retelling of the meeting.

## Principles

1. **Nothing without a source.** Every decision, action item and open question cites the speaker and timestamp (or line reference if there are no timestamps) it came from. If you can't point to a line, leave the item out.
2. **Classify strictly.** Proposals, opinions and "we should probably…" are not decisions. A **decision** needs explicit agreement or a call by someone with authority to make it, and nobody pushing back after it.
3. **Never invent owners or dates.** If no owner or due date was said, write `Owner: unassigned` / `Due: not stated`. Do not infer either from someone's role.
4. **Neutral, plain language.** No adjectives about tone ("productive discussion", "great alignment"). No praise or padding. Paraphrase. Quote only when the exact wording matters, such as a commitment or a number, and keep quotes under 15 words.
5. **Keep it short.** The digest should run about 10–15% of the transcript's length or less. Leave out small talk, logistics and things people said again.

## Workflow

### 0. Get the transcript
Do this before anything else. If a transcript is already attached or pasted, go to step 1.

Otherwise, check whether a Microsoft Teams or Loom MCP tool is connected in this session.

- **Connected:** list the user's recent meetings or recordings from it and ask which one to digest. Fetch that transcript, then go to step 1. If the meeting has no transcript (for example, transcription was off), go to **No transcript: transcribe the recording** below.
- **Not connected:** don't start. Ask the user to do one of the following, and reply with only this:

```
To digest a meeting, either:
A. Upload or paste the transcript (.vtt, .srt, .docx, .txt, .md), or the recording (.mp4, .mov, .webm, .m4a, .mp3) if there's no transcript, or
B. Connect the Microsoft Teams or Loom MCP and tell me which meeting.

Meeting: <title, if not in the file>
Output: full digest | exec version | follow-up message
Context: <project, screen or flow, anything the transcript won't say>
```

If Meeting, Output or Context is left blank, use the defaults: full digest, and take the title and context from the transcript.

#### No transcript: transcribe the recording
If there is no transcript but there is a recording (from the Teams or Loom tool, or a video or audio file the user uploaded), transcribe the recording instead of stopping. This needs a shell that can run `ffmpeg` and a speech-to-text model such as Whisper.

1. Download the recording. If the tool gives no download link, or the download is refused, ask the user to download it and upload it here.
2. Extract the audio: `ffmpeg -i <recording> -vn -ac 1 -ar 16000 audio.wav`
3. Transcribe it with timestamps, for example `whisper audio.wav --model small --output_format vtt`. Install the model first if it's missing. Use a larger model if the audio is noisy or the language isn't English.
4. Label speakers only if a diarisation step ran (for example, WhisperX with pyannote) or the recording carries speaker names. Otherwise leave the labels out and attribute items as `(unattributed, <timestamp>)`. Never guess who spoke from the content.
5. Treat the output as the transcript and go to step 1. Under **Gaps**, note that the transcript was generated from the recording, whether speakers are labelled, and any stretch the model marked as inaudible.

If there is no shell, or no way to install a transcription model, say so and ask the user for the transcript or a transcribed file. Don't summarise from the meeting's title, description or chat alone.

### 1. Ingest
- Accept: `.vtt`, `.srt`, `.docx` (Teams export), `.txt`, `.md`, or pasted text.
- For VTT/SRT: strip cue numbers and timing markup, keep `HH:MM:SS` start times, and merge consecutive cues from the same speaker.
- For Teams `.docx`: extract the speaker name and timestamp from each block.
- Normalise speaker labels (e.g. `Sid S.`, `Siddhartha Sengupta` → one name). If labels are generic (`Speaker 1`), keep them. Don't guess identities.
- If the transcript has no speaker labels, say so at the top and attribute items as `(unattributed, ~line N)`.

### 2. Context check
Before summarising, find out from the transcript or the user:
- Meeting purpose / title
- Participants
- Any project or product the meeting concerns

If the purpose isn't clear and the user isn't around to ask, infer it from the first few minutes and label it `Purpose (inferred):`.

### 3. Extract (in this order)

| Category | Include when | Exclude |
|---|---|---|
| **Decisions** | Explicit agreement, a call made by an owner, "let's go with X" with no objection after | Suggestions, preferences, things deferred to later |
| **Action items** | Someone commits to doing something ("I'll…", "X will…", or is asked and accepts) | Vague intents with no doer ("someone should look at…") go under Open questions |
| **Open questions / unresolved** | Raised but not answered; disagreement left open; explicitly parked | Rhetorical questions |
| **Key points** | Facts, constraints, data, risks or context that shape the decisions | Repetition, status updates nobody discussed |
| **Changed positions** | Someone reverses or narrows an earlier stance in the meeting | — |

**Delegation and closure count as decisions.**
- A call explicitly handed to a named person or team ("you can explore this", "I'll leave it up to you", "it's up to you to decide") is a decision, not an open question. Record it as `Decided: <owner> to decide <what>`, note any stated preference, and add a matching action item.
- Tentative wording ("maybe we'll use…", "that should work") followed by agreement ("correct, correct") and then a closing remark with no objection ("I think this covers all scenarios") is a decision. Before treating something as open, read on to where the topic ends. Don't judge it by the first hedged line.
- An item is an open question only if the topic ends with no agreement and no owner.

For each decision, also capture:
- **Scope**: what it applies to (screen, flow, feature, component, policy)
- **Rationale**: only if someone stated it
- **Alternatives rejected**: only if discussed

### 4. Verify
Before writing the output, re-scan the transcript for:
- Decisions that were later reversed in the same meeting. Keep only the final state and note the reversal under Changed positions.
- Action items buried in the closing minutes ("so I'll send that over").
- Anything you classed as a decision that only one person stated. Downgrade it to Key point or Open question unless an owner made the call.
- Every open question: read from where it was raised to where the topic ends. If it was handed to someone, or agreed and then closed with no objection, move it to Decisions.

## Output format

```markdown
# <Meeting title> — <date if known>
**Participants:** …
**Purpose:** … (or Purpose (inferred): …)

## TL;DR
**Agreed:** 1–2 sentences on what the meeting settled.

**Handed to:** (only if any call was delegated)
- <Named person>: <what they decide>

**Still open:** (only if open questions exist) one sentence.

**Next steps:**
- <Named person>: <action> (<due, if stated>)
- Next meeting / check-in, if one was set

## Decisions
1. **<Decision>** Scope: <scope>
   - **Rationale:** … (if stated)
   - **Rejected:** … (if discussed)
   - **Interaction:** … (if described)

   ↳ `<Speaker> <timestamp>` `<Speaker> agreed <timestamp>`

## Action items
| # | Action | Owner | Due | Source |
|---|---|---|---|---|
| 1 | … | … | … | `<Speaker> <timestamp>` |

## Open questions
- <Question>. Status: parked / disagreement / needs input from <X>

  ↳ `<Speaker> <timestamp>`

## Key points
- …

## Changed positions
- <Speaker> moved from X to Y

  ↳ `<t1>` → `<t2>`

## Gaps
- Missing speaker labels, inaudible sections, cut-off transcript, ambiguous references ("that one", "the other screen") that couldn't be resolved.

## Follow-up tasks
Reply with `1`:
1. **Meeting minutes message**: draft a message to the participants with decisions, owners and next steps
```

Leave out any section with no content. Don't write "None". Always include **Follow-up tasks**.

**Named stakeholders:** every entry under **Handed to** and **Next steps** names a person, taken from the transcript. If a call or action went to a team with no one named ("engineering will decide"), write the team and `no one named`, e.g. `Engineering (no one named)`, and list it under Gaps so the user can fill in a name. Don't pick a person from the team yourself.

**Next steps** in the TL;DR are the 2–4 most important action items, plus any next meeting or check-in that was agreed. They must match the Action items table. Don't add anything that isn't there.

**Follow-up tasks as buttons:** if an inline widget tool with `sendPrompt` is available (e.g. the Visualizer's `show_widget`), leave the Follow-up tasks list out of the markdown and render it as a widget after the digest instead. Load the widget guide first if it isn't loaded. The widget has one button with a short label, a one-line description and a ↗ arrow:
- **Draft meeting minutes ↗**: `sendPrompt('Draft the meeting minutes message for the <meeting title> digest above.')`

Put no other text inside the widget. If no widget tool is available, use the numbered list.

**Follow-up tasks:** when the user replies `1` or clicks the minutes button, run the Follow-up message variant as meeting minutes: TL;DR, decisions in one line each, action items with owners and due dates, and next steps, ready to paste into Teams or email. Leave out the source lines in that message.

**Formatting sources:** sources never appear as a bullet next to Rationale, Rejected or Interaction. They go on a separate last line, after `↳`, with each speaker and timestamp in its own code span, and nothing else on the line. Use the same code spans for timestamps everywhere else, including the Source column of the table and any timestamp inside prose.

## Variants (only on request)
- **Exec / stakeholder version**: TL;DR + Decisions + Action items only.
- **Follow-up message**: short message to participants listing decisions and owners, ready to paste into Teams or email.

## Edge cases
- **Very long transcripts (>2h)**: split into topic segments first, extract per segment, then merge and deduplicate.
- **Multiple meetings in one file**: ask, or split by date or title markers.
- **Non-English or mixed language**: summarise in the user's language and keep original-language quotes as they are.
- **Confidential content**: don't move it out of the conversation (no publishing or sharing) unless the user asks.