# Voice Note Video Edit

## Lock the specification before rendering

- Keep a settings ledger for the edit and update it on every revision. Record the source, crop bounds, transcript corrections, subtitle position and animation, voice level, and music track with its start offset, level and ducking choice, then change only what the user asked to change and preserve every approved setting.

- Treat lines the user draws on a frame as instructions, never as content. Crop exactly where the marks say, including a name or bubble the user wants cut in half, and remove the marker pixels themselves wherever they fall inside or on the edge of the crop.

- Re-derive crop bounds and timings from scratch when the user swaps in a new source video. Carry over the approved style from the ledger, but never reuse pixel bounds or timings measured on the old source.

- Stop and wait when the user says to hold on mid-revision. Resume from the ledger when they return instead of finishing the superseded version.

## Build the subtitles from the voice

- Transcribe with word level timing and animate the subtitles to the spoken words when the user asks for frame by frame or animated captions.

- Place subtitles where the user named, such as the middle of the frame or the middle of the voice note bubble. Do not fall back to a bottom default on a chat screenshot edit after the user has asked for a central placement.

- Let a transcript correction from the user override the transcription everywhere it occurs. Names and terms the speaker uses are exactly what automatic transcription mishears, so apply the correction before the next render and keep it in the ledger.

## Mix the voice and backsound so both can be heard

- Raise a quiet voice recording to a clear, even level and check the result for clipping. Report the level change in plain terms the user can judge by ear.

- Start a supplied track at the exact offset the user named and mix it under the voice at a level that stays audible. A bed the user cannot hear is a failed mix, so when they ask for louder, raise it by a clear step and verify audibility against the voice before delivering again.

- Say plainly whether the music level is stable or ducking under the voice, because ducking is audible as the music rising and falling. Switch to a stable level at once when the user asks for it, set between the ducked and unducked levels, and record the choice in the ledger.

- Ask the user to supply a commercial track as a file, or point them to the posting platform music library, instead of downloading the official recording yourself. For a freely licensed track, give the exact credit line to paste into the caption.

## Verify before every delivery

- Sample frames from the start, middle and end of the rendered file and inspect them enlarged, including all four edges. Confirm the crop matches the marks, no marker remnant survives on any edge, and the subtitles sit where the ledger says before claiming any of it in the reply.

- Check the rendered audio levels for voice clarity, music audibility and clipping. Never claim a marker is gone or a level is fixed from the render settings alone.

- Deliver each revision under a new file name so versions stay distinct in the chat. Name what changed against the previous version and leave the earlier approved version recoverable.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Render a short preview segment first when the crop, subtitle placement or music level is still being chosen, so the user approves the look and mix before a full render.

- Use the transcribe_recordings skill for long recordings that need bounded chunk transcription, then bring its word timings back into this edit.
