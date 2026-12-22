---
title: "How do I decide when to cut away from a speaker in an interview?"
description: "Compare two cuts in Luka Lukša’s tutorial. Then move a picture cut by twelve frames and test what viewers infer from a pause in an oral history interview."
category: "Audiovisual editing"
category_id: "audiovisual"
difficulty: "intermediate"
time: "30–45 min"
tags: [interview, oral-history, directing, editing, sound, audiovisual-sources]
status: draft
translation_status: "Machine-assisted draft awaiting language and subject review"
---

# How do I decide when to cut away from a speaker in an interview?

<div class="answer-meta" markdown>
<span>Audiovisual editing</span><span>intermediate</span><span>30–45 min</span>
</div>

## What you are trying to do

A woman asks, “Ticked it all off already, or what?” When should we see the pen? If we see it first, we can anticipate the question. If we stay with the group a moment longer, the question can direct our eyes to the page.

In an oral history interview, a cut like this can change what a pause seems to mean. **Directing determines which gestures we can see. Editing determines which ones we see alongside a particular word.** In digital humanities, we can treat the edited excerpt as a quotation from an audiovisual source. Anyone with access to the original should be able to locate the passage and see what the edit leaves out.

Make two versions of one answer. Choose the cut that makes the thought easiest to follow while preserving what the speaker actually said. Be prepared to keep the uncut take.

## Watch the cut with Luka Lukša

In his [student video tutorial on Trim Mode](https://youtu.be/sDaQF_UT1ZE), **Luka Lukša** shows how he edits a scene in Avid Media Composer. Start with two short passages. The times here refer to the tutorial.

1. [02:35 · The first cut](https://youtu.be/sDaQF_UT1ZE?t=155). Watch the classroom. By the time the woman starts speaking, we have already seen the hand marking the sheet. Listen for the change Luka wants to make.
2. [04:31 · The revised cut](https://youtu.be/sDaQF_UT1ZE?t=271). The classroom stays on screen longer. The pen appears almost as the question begins. Play both passages again. When did you first know what she was asking about?

To see how Luka gets there, go back to [03:03 · Selecting tracks](https://youtu.be/sDaQF_UT1ZE?t=183). Watch which audio clips follow the picture. Later he [lets us hear the next shot while the previous picture is still on screen](https://youtu.be/sDaQF_UT1ZE?t=407). Editors call this a **J-cut**. Try listening with your eyes closed, then watching with the sound off. Where would you put the boundary each time?

## What you need

For this exercise at the Academy of Theatre, Radio, Film and Television (AGRFT) in Ljubljana, work in pairs with a camera or phone, headphones and an editor that lets you select picture and sound separately. You should be able to put a clip on a timeline and step through it one frame at a time. Use the staged lines below or material cleared for the exercise. Keep the original recording intact. Agree separately on who may see the rushes and the finished edit.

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

“The speaker looks down” is an observation. “The speaker regrets leaving the stage” is a reading. Which detail encouraged that reading? If both cuts suggest the company disbanded, try staying on the face for the whole answer. The interview only places the final performance **in this theatre**.

## Which trim do I need?

- **Roll** moves the boundary between two shots while keeping their combined duration fixed. In Media Composer, enter Trim Mode and select both rollers at the V1 cut. In DaVinci Resolve, use Trim Edit Mode and drag the centre of the video cut. If linked selection also picks up sound, temporarily disable it and restore it afterwards.
- **Slip** keeps both cuts in place and changes which part of the source plays between them. Compare [the dog jumping immediately at 06:08](https://youtu.be/sDaQF_UT1ZE?t=368) with [the original wait at 06:15](https://youtu.be/sDaQF_UT1ZE?t=375). The four frames in [Luka’s trim display at 05:43](https://youtu.be/sDaQF_UT1ZE?t=343) show the previous shot’s end, the selected shot’s start and end, and the next shot’s start.
- **Ripple** shifts later material on affected tracks. **Overwrite** replaces material at an existing position. [Luka compares them at 01:21](https://youtu.be/sDaQF_UT1ZE?t=81). After either operation, check what happened to the next line of dialogue.

## Output

Hand in two captioned excerpts, the marked transcript and a short edit log. Identify the source files, source timecodes, frame rate, software version, tracks changed and permitted audience. Include a decision another editor can check.

> Example log · B, 25 fps. V1 cut moved from 04:00 to 04:12. A1 unchanged. I kept B so the viewer can see the speaker look down. The close-up was filmed afterwards. What caught the speaker’s eye remains an open question.

## Check yourself

- Step through 04:00–04:11. Do those twelve frames account for the whole difference? From 04:12 onwards the pictures should match.
- Can someone using the transcript and log locate the full answer, including the qualification, in the unedited recording?
- Do the captions preserve the pause and the final words? Describe the glance and the insert for anyone who cannot see them.

## Common traps

- **Moving the whole insert.** If the return to the face moves too, undo and select the first edit point only.
- **Manufacturing a reaction.** A glance borrowed from a different answer can make the speaker seem to respond to something they never heard. Return to the continuous take.
- **Treating a classroom impression as a finding.** A viewer’s response helps you revise the cut. A claim about the speaker’s intentions needs independent evidence.

## Sources and credit

Luka Lukša created the linked video. The interview and the two versions above are a separate teaching exercise. The handbook licence covers the handbook text. Separate terms apply to the linked video.

- Avid, [Media Composer Editing Guide, 2022.x](https://resources.avid.com/SupportFiles/attach/Media_Composer_Editing_Guide_2022.x.pdf), pp. 678, 681–683, 687–689 and 691.
- Blackmagic Design, [The Editor’s Guide to DaVinci Resolve 20](https://documents.blackmagicdesign.com/UserManuals/DaVinci-Resolve-20-Editors-Guide.pdf), lesson 2, pp. 86–96.
- Oral History Association, [Oral History Best Practices](https://oralhistory.org/best-practices/), especially “Preservation” and “Access & Use”.

*Machine-assisted draft for language and subject review.*
