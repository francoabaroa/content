---
title: "Prototype Changelog-Ready AI Transcription with Sapat"
description: "Use Sapat in a Daytona workspace to prototype an AI transcription workflow for reviewed release notes."
date: 2026-05-11
author: "Franco Abaroa"
tags: ["daytona", "sapat", "transcription", "release-notes"]
---

# Prototype Changelog-Ready AI Transcription with Sapat

# Introduction

Product demo recordings are full of release-note raw material: what changed, why it matters, which edge cases were fixed, and what customers should try next.
The problem is that the useful details are usually buried inside long calls, sprint reviews, QA walkthroughs, or Loom videos.
By the time an engineer or product marketer opens the recording, the memory of the release is already fading.

This guide shows how to use [Sapat](https://github.com/nkkko/sapat) inside a [Daytona workspace](../definitions/20240819_definition_daytona%20workspace.md) as a working demo for an AI-enabled transcription workflow.
Sapat handles the first pass: it converts `.mp4` files to MP3 with `ffmpeg`, sends the audio to OpenAI, Groq, or Azure OpenAI, and writes a sidecar `.txt` transcript.
Around that working tool, you will add the product workflow that makes the prototype useful: naming conventions, provider selection, prompts, transcript review, evidence packets, and a final Markdown draft that is ready for a changelog pull request.

The point is not only to transcribe a file.
The point is to see how a small AI tool becomes dependable when it has repeatable setup, controlled inputs, auditable outputs, and a human review loop.
You will leave the workspace with a transcript, a reviewed evidence packet, and a structured release-note draft that another teammate can audit quickly.

## TL;DR

- **Use Daytona for reproducibility:** Run Sapat from the same workspace each time so `ffmpeg`, provider credentials, and file naming stay consistent.
- **Use Sapat as the working AI-tool demo:** Pick `--api openai`, `--api groq`, or `--api azure` and save one `.txt` transcript per demo recording.
- **Add release-note structure:** Extract shipped changes, user impact, migration notes, screenshots to collect, and open follow-ups.
- **Keep evidence traceable:** Store transcript excerpts and timestamps in a [transcript evidence packet](../definitions/20260511_definition_transcript_evidence_packet.md) before writing the public changelog.
- **Review before publishing:** Treat the model output as an input, not the final source of truth. Confirm every release-note claim against code, issues, or product owner review.

## Prerequisites

To follow this guide, you need:

- A Daytona installation and access to create a workspace.
- Python 3.6 or newer in the workspace.
- `ffmpeg` available in the workspace image or installed inside the workspace.
- API credentials for at least one supported transcription provider:
  - OpenAI
  - Groq Cloud
  - Azure OpenAI
- One or more `.mp4` product demo recordings.
- A repository or notes folder where you keep release-note drafts.

![Workflow for converting demo recordings into reviewed release notes](assets/20260511_build_changelog_ready_release_notes_with_sapat_img1.svg)

## Step 1: Define the Prototype Boundary

Before setting up the workspace, decide what the prototype should prove. In this guide, the prototype is not a general meeting-summary bot. It is a focused AI workflow that turns product demo recordings into release-note evidence.

That boundary matters because AI-enabled tools fail when they accept vague inputs and promise vague outputs. Write the boundary down:

```text
Input: product demo recordings for one release train
AI step: Sapat transcription through one selected provider
Review step: evidence packet with transcript excerpts and owner status
Output: changelog-ready Markdown draft
```

This gives the workflow a clear contract. Sapat is responsible for transcription. The evidence packet is responsible for review. The changelog draft is responsible for public communication.

## Step 2: Create a Daytona Workspace for Sapat

Start by creating a clean [remote development environment](../definitions/20240819_definition_remote%20development%20environment.md) from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Daytona opens the project in a workspace so the setup does not depend on your laptop state.
That matters for release notes because reproducibility is part of the editorial process.
If a teammate needs to reproduce a transcript, they should be able to use the same workspace recipe, provider, prompt, and source file names.

Inside the workspace, install Sapat's Python dependencies:

```bash
pip install -r requirements.txt
```

Sapat also needs `ffmpeg` because it converts each input video into an MP3 file before transcription. Confirm it is available:

```bash
ffmpeg -version
```

If the command is missing, install it in the workspace image or workspace shell according to your team's Daytona base-image policy. Avoid installing one-off dependencies on a personal machine when the workflow is meant to be repeatable.

## Step 3: Configure Transcription Providers

Sapat supports OpenAI, Groq Cloud, and Azure OpenAI through its `--api` option. Put provider secrets in a `.env` file inside the workspace and keep that file out of version control.

For OpenAI:

```bash
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq:

```bash
GROQCLOUD_API_KEY=your_groq_api_key
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI:

```bash
AZURE_OPENAI_API_KEY=your_azure_api_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

**Note:** Sapat requires `--api` on each run. That is useful for release operations because you can record exactly which provider produced a transcript.

## Step 4: Organize Demo Recordings for Release Notes

Before running transcription, give every source recording a release-oriented file name. Good names reduce confusion later when a team is reviewing several demos for the same release.

Use a structure like this:

```text
release-notes-input/
  2026-05-11_checkout-flow-demo.mp4
  2026-05-11_billing-retry-demo.mp4
  2026-05-11_admin-audit-log-demo.mp4
```

Each file name should include:

- The recording date.
- The feature or workflow.
- The word `demo`, `qa`, `migration`, or `support` to describe the source.

This is not just housekeeping. The output transcript will use the same base file name with a `.txt` extension, so a clean input name becomes a clean transcript name.

## Step 5: Transcribe a Single Demo

Run Sapat on one file first so you can confirm provider credentials, audio quality, and transcript shape:

```bash
sapat release-notes-input/2026-05-11_checkout-flow-demo.mp4 \
  --api openai \
  --quality H \
  --language en \
  --prompt "Product demo for checkout release notes. Preserve feature names, error messages, and UI labels." \
  --temperature 0
```

Sapat will:

1. Convert the `.mp4` file to `.mp3` with `ffmpeg`.
2. Send the MP3 to the selected provider.
3. Write `release-notes-input/2026-05-11_checkout-flow-demo.txt`.
4. Delete the temporary MP3 file after transcription.

Use `--quality H` for release-note source material when the recording has product names, UI labels, or code identifiers. Lower settings may be fine for quick internal notes, but release notes need fewer transcription mistakes.

If your recording includes a lot of product-specific language, make the prompt specific:

```bash
--prompt "Terms to preserve: Checkout Retry, PaymentIntent, webhook replay, admin audit log, idempotency key."
```

The prompt will not make the transcript perfect, but it helps the model preserve the words that matter most during release-note review.

## Step 6: Process a Folder of Recordings

After one file works, run Sapat against the folder:

```bash
sapat release-notes-input \
  --api groq \
  --quality H \
  --language en \
  --prompt "Product demo recordings for release notes. Preserve feature names, UI labels, API names, and migration warnings." \
  --temperature 0
```

When the input path is a directory, Sapat processes every `.mp4` file in that directory and writes one `.txt` transcript beside each recording.

For a changelog workflow, do not mix unrelated releases in the same folder. Keep one folder per release train:

```text
release-notes/
  2026-05-11/
    input/
    transcripts/
    evidence/
    draft.md
```

After transcription, move the `.txt` files into `transcripts/`:

```bash
mkdir -p release-notes/2026-05-11/transcripts
mv release-notes-input/*.txt release-notes/2026-05-11/transcripts/
```

## Step 7: Treat Correction as a Review Aid

Sapat includes a `--correct` flag that can ask a chat model to clean up the transcript after transcription. That can be helpful for punctuation and obvious spelling mistakes, but release notes need a stricter review path than a corrected transcript alone.

Use correction only as an intermediate review aid:

```bash
sapat release-notes-input/2026-05-11_checkout-flow-demo.mp4 \
  --api openai \
  --quality H \
  --language en \
  --prompt "Preserve product names, UI labels, API names, and migration warnings." \
  --temperature 0 \
  --correct
```

Before relying on corrected output, confirm the selected provider's correction path works in your workspace.
Then compare corrected text against the raw transcript for any changed product names, numbers, or migration details.
A corrected transcript can make review easier, but it should not replace owner verification.

## Step 8: Build a Transcript Evidence Packet

Raw transcripts are too noisy to become release notes directly. First, create an evidence packet. This packet is a short Markdown file that ties every public claim to a transcript excerpt and a review status.

Create one packet per release:

```bash
mkdir -p release-notes/2026-05-11/evidence
touch release-notes/2026-05-11/evidence/checkout-flow.md
```

Use this structure:

```markdown
# Checkout Flow Evidence Packet

## Source

- Recording: 2026-05-11_checkout-flow-demo.mp4
- Transcript: transcripts/2026-05-11_checkout-flow-demo.txt
- Provider: openai
- Sapat command: sapat release-notes-input/2026-05-11_checkout-flow-demo.mp4 --api openai --quality H --language en --temperature 0

## Candidate Release Notes

### Checkout retries now preserve idempotency keys

- Transcript excerpt: "The retry button now reuses the original idempotency key instead of creating a duplicate charge."
- Recording timestamp: 00:04:18
- Evidence owner: Payments engineer
- Verification link: issue or pull request URL
- Status: reviewed

### Admins can replay failed webhooks

- Transcript excerpt: "In the admin panel, support can select a failed webhook and replay it after checking the destination."
- Recording timestamp: 00:07:42
- Evidence owner: Support tooling owner
- Verification link: issue or pull request URL
- Status: needs product review
```

The packet forces a useful separation:

- **Transcript excerpt:** What the recording appears to say.
- **Recording timestamp:** Where the reviewer can find the claim in the original demo.
- **Verification link:** The source of truth that proves the release note.
- **Status:** Whether the note is ready for the public changelog.

Do not publish a release-note claim just because it appears in a transcript. Confirm it with code, issues, documentation, or a teammate who owns the feature.

## Step 9: Convert Evidence into a Changelog Draft

Once the packet is reviewed, turn it into a changelog draft. Keep the public draft short and clear:

```markdown
# Release Notes: 2026-05-11

## Added

- Admins can replay failed webhooks from the admin panel after reviewing the destination and payload.

## Improved

- Checkout retries now reuse the original idempotency key, reducing the risk of duplicate charges during payment recovery.

## Fixed

- Billing retry events now include clearer failure messages for support handoff.

## Migration Notes

- No customer action is required.
```

For each bullet, check the evidence packet before publishing:

- Does the note describe user-visible behavior?
- Is the wording understandable without internal project names?
- Does the note avoid overpromising?
- Is there a verification link?
- Did the feature owner review the claim?

## Step 10: Add a Lightweight Review Checklist

Release notes should be written like product communication, not raw meeting notes. Add a checklist to the bottom of the evidence packet and complete it before opening a changelog pull request:

```markdown
## Review Checklist

- [ ] Transcript generated with recorded provider and command.
- [ ] Product names and UI labels checked against the product.
- [ ] Every public claim linked to an issue, PR, or owner review.
- [ ] Migration notes confirmed with engineering.
- [ ] Screenshots or GIFs requested for visual changes.
- [ ] Sensitive customer names, emails, and internal-only details removed.
```

This checklist is especially important when recordings include customer calls or support reproductions. If the transcript includes private data, summarize the behavior without copying personal details into the release note.

## Step 11: Troubleshooting

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` inside the Daytona workspace or update the workspace image. Sapat depends on `ffmpeg` for the MP4-to-MP3 conversion step.

**Problem:** Sapat says `--api` is missing.

**Solution:** Add one of the supported providers explicitly:

```bash
--api openai
--api groq
--api azure
```

**Problem:** The transcript misses product names.

**Solution:** Re-run with a stronger `--prompt` that lists product names, UI labels, API names, and domain terms. Keep `--temperature 0` for deterministic release-note source material.

**Problem:** The output is too noisy for release notes.

**Solution:** Build the evidence packet from short excerpts instead of trying to rewrite the whole transcript. Release notes should summarize confirmed changes, not preserve the entire meeting.

**Problem:** The transcript includes private customer data.

**Solution:** Keep the transcript in the private workspace, quote only the minimum needed excerpt, and write the public release note in generalized language. Ask the feature owner to review any sensitive claim before publishing.

## Confirmation

You have completed the workflow when you have:

- A Daytona workspace that can run Sapat.
- One `.txt` transcript per `.mp4` demo recording.
- An evidence packet that lists candidate release notes, transcript excerpts, owners, and verification links.
- A reviewed Markdown changelog draft.
- A checklist showing that sensitive details and unverified claims were removed.

At that point, the transcript has served its real purpose. It helped you recover important release context from product demos without turning the recording itself into an unreviewed source of truth.

## Conclusion

Sapat is useful beyond raw transcription. Inside Daytona, it becomes a compact example of how to prototype an AI-enabled developer tool: isolate the environment, choose the provider deliberately, keep the source files organized, and make every model output reviewable.

The release-note workflow is the practical test case.
Use provider prompts to preserve product terms, evidence packets to keep claims traceable, and reviewer checklists to prevent internal or sensitive details from leaking into public release notes.
That gives AI engineers a practical workflow for turning demo recordings into changelog-ready material without losing accuracy or accountability.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona workspace definition](../definitions/20240819_definition_daytona%20workspace.md)
- [Environment variables definition](../definitions/20241126_definition_environment_variables.md)
- [Transcript evidence packet definition](../definitions/20260511_definition_transcript_evidence_packet.md)
