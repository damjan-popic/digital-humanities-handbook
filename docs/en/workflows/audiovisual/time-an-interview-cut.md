---
title: "How do I decide when to cut away from a speaker in an interview?"
description: "Move the picture cut in an interview by twelve frames while keeping the sound in sync. Compare both edits with the original recording."
category: "Audiovisual editing"
category_id: "audiovisual"
difficulty: "intermediate"
time: "30–45 min"
tags: [interview, oral-history, directing, editing, sound, audiovisual-sources]
translation_status: "Machine-assisted translation"
---

# How do I decide when to cut away from a speaker in an interview?

**Author** · Luka Lukša

<div class="answer-meta" markdown>
<span>Audiovisual editing</span><span>intermediate</span><span>30–45 min</span>
</div>

## What you are trying to do

Make two versions of the same interview excerpt. In the second version, cut from the speaker’s face to a close-up twelve frames later. Keep the original sound and the return to the face in exactly the same place.

Compare both versions with the unedited interview. A cut can hide a gesture or associate it with a different part of the answer. When you use an interview as a source in oral history research, record the timecodes of the excerpt and identify any shots filmed separately. This lets another researcher check the edit against the recording.

## Comparing two cuts

The [video tutorial on trimming](https://youtu.be/sDaQF_UT1ZE) uses Avid Media Composer. In the two examples below, note when the picture changes in relation to the start of the question.

1. [02:35 · First edit](https://youtu.be/sDaQF_UT1ZE?t=155). The cut from the classroom to a close-up of the sheet comes about a second before the question.
2. [04:31 · Revised edit](https://youtu.be/sDaQF_UT1ZE?t=271). The classroom shot lasts longer. The cut to the close-up now falls at the start of the question.

At [03:03](https://youtu.be/sDaQF_UT1ZE?t=183), check which sound and picture tracks are selected for the trim. At [06:47](https://youtu.be/sDaQF_UT1ZE?t=407), the sound of the next shot begins before the picture changes. This is a **J-cut**.

## What you need

For the AGRFT exercise, work in pairs. You need a camera or phone, headphones and an editor that lets you select picture and sound separately. You should be able to put a clip on a timeline and step through it one frame at a time. Use the staged lines below or material cleared for the exercise. Keep the original recording intact. Agree separately on who may see the rushes and the finished edit.

## Workflow

### 1. Direct a short interview

Set the camera to 25 frames per second for both shots if possible. Ask a performer, “What do you remember about closing night?” Use a twelve-second stretch of the continuous take that includes the answer **“That was our last performance … in this theatre.”** Frame the face and eyes. During the pause, have the performer glance down at a theatre programme. Keep rolling through the end of the answer and record a few seconds of room tone.

Then shoot a six-second close-up of the programme. Keep it still and leave a second of spare footage at each end. Log this shot as a separately filmed insert. It can show the audience what the programme looks like. It cannot establish exactly what the speaker saw at that moment.

### 2. Find the pause in the recording

Listen without watching. Mark the end of “performance” and the start of “in this theatre” in a short transcript. Now watch the take. Does the glance fall between the two markers? If it falls elsewhere, use its actual timing and adjust the example below. Keep the words that limit the claim to this venue.

### 3. Make two cuts with identical sound

For this example, the glance starts four seconds in. A and B label the two edits of this interview. Set the sequence to 25 frames per second. The table uses **seconds:frames** measured from the start of each clip or sequence. Each end time is the first frame left out.

| Decision | A · Cut on the glance | B · Hold the face |
|---|---|---|
| Cut to the programme | 04:00 | 04:12 |
| Frames used from the insert | 01:00–05:00 | 01:12–05:00 |
| Return to the face | 08:00 | 08:00 |
| Original interview sound | 00:00–12:00 | 00:00–12:00 |

**With a roll tool**

1. Put the continuous take on V1 and its sound on A1. Lock A1. In version A, replace the picture from 04:00 to 08:00 with four seconds of the insert, starting one second into its source. Leave the insert audio out.
2. Duplicate the sequence. In B, select **both sides of the first picture cut** on V1. Inspect the last frame of the face and the first frame of the programme. Roll the cut twelve frames to the right. The face gains 0.48 seconds and the programme loses exactly as much.

**Without a roll tool**

Keep the full interview on V1 and A1 in both versions. In A, place the silent insert on V2 from 04:00 to 08:00, starting at 01:00 in the insert source. Duplicate the sequence. In B, trim twelve frames from the left edge of the insert without moving its right edge.

Whichever method you use, loop the pause with a little speech on either side. Check lip sync when the face returns.

### 4. Screen the two versions

Show one version to a classmate who has not seen the take. Ask **“What ended that evening?”** and **“What did you notice during the pause?”** Write down the answer before showing the second version. Have another pair reverse the order. Compare their accounts with the complete answer and the visible gesture in the original.

Distinguish what viewers saw from what they inferred. A downward glance is visible in the recording. The reason for it may be unclear. The phrase “in this theatre” limits the statement to one venue. If viewers understood it as the company’s last performance anywhere, screen the uncut answer for comparison.

## Which trim do I need?

- **Roll** moves the boundary between two shots while keeping their combined duration fixed. In Media Composer, enter Trim Mode and select both rollers at the V1 cut. In DaVinci Resolve, use Trim Edit Mode and drag the centre of the video cut. If linked selection also picks up sound, temporarily disable it and restore it afterwards.
- **Slip** keeps both cuts in place and changes which part of the source plays between them. Compare [the dog jumping immediately at 06:08](https://youtu.be/sDaQF_UT1ZE?t=368) with [the original wait at 06:15](https://youtu.be/sDaQF_UT1ZE?t=375). The four frames in [the trim display at 05:43](https://youtu.be/sDaQF_UT1ZE?t=343) show the previous shot’s end, the selected shot’s start and end, and the next shot’s start.
- **Ripple** shifts later material on affected tracks. **Overwrite** replaces material at an existing position. [Compare both operations at 01:21](https://youtu.be/sDaQF_UT1ZE?t=81). After either operation, check what happened to the next line of dialogue.

## Output

Hand in two captioned excerpts, the marked transcript and a short edit log. Identify the source files, source timecodes, frame rate, software version, tracks changed and permitted audience. Include a decision another editor can check.

> Example log · B, 25 fps. V1 cut moved from 04:00 to 04:12. A1 unchanged. I kept B so the viewer can see the speaker look down. The close-up was filmed afterwards. The recording does not show what the speaker was looking at.

## Check yourself

- Step through 04:00–04:11. Do those twelve frames account for the whole difference? From 04:12 onwards the pictures should match.
- Can someone using the transcript and log locate the full answer, including the qualification, in the unedited recording?
- Do the captions preserve the pause and the final words? Describe the glance and the insert for anyone who cannot see them.

## Common traps

- **Moving the whole insert.** If the return to the face moves too, undo and select the first edit point only.
- **Manufacturing a reaction.** A glance borrowed from a different answer can make the speaker seem to respond to something they never heard. Return to the continuous take.
- **Treating a classroom impression as a finding.** A viewer’s response helps you revise the cut. A claim about the speaker’s intentions needs independent evidence.

## Sources

The interview exercise was developed for the handbook. The handbook licence does not extend to the linked video.

- Avid, [Media Composer Editing Guide, 2022.x](https://resources.avid.com/SupportFiles/attach/Media_Composer_Editing_Guide_2022.x.pdf), pp. 678, 681–683, 687–689 and 691.
- Blackmagic Design, [The Editor’s Guide to DaVinci Resolve 20](https://documents.blackmagicdesign.com/UserManuals/DaVinci-Resolve-20-Editors-Guide.pdf), lesson 2, pp. 86–96.
- Oral History Association, [Oral History Best Practices](https://oralhistory.org/best-practices/), especially “Preservation” and “Access & Use”.

*The translation was prepared with AI assistance.*
