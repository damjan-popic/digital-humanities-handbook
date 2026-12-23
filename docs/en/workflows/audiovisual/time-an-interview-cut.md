---
title: "How do I decide when to cut away from a speaker in an interview?"
description: "Choose when to cut away from a speaker, keep the interview audio in sync and document the edit."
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

Decide when to cut from the speaker to a related image and when to return. Keep the interview audio continuous so you can compare different picture cuts against the same words.

A cut can hide a gesture or associate it with a different part of the answer. When you use an interview as a research source, record the timecodes of the excerpt and identify any images added during editing. This lets another researcher check the edit against the recording.

## Comparing two cuts

The [video tutorial on trimming](https://youtu.be/sDaQF_UT1ZE) uses Avid Media Composer. In the two examples below, note when the picture changes in relation to the start of the question.

1. [02:35 · First edit](https://youtu.be/sDaQF_UT1ZE?t=155). The cut from the classroom to a close-up of the sheet comes about a second before the question.
2. [04:31 · Revised edit](https://youtu.be/sDaQF_UT1ZE?t=271). The classroom shot lasts longer. The cut to the close-up now falls at the start of the question.

At [03:03](https://youtu.be/sDaQF_UT1ZE?t=183), check which sound and picture tracks are selected for the trim. At [06:47](https://youtu.be/sDaQF_UT1ZE?t=407), the sound of the next shot begins before the picture changes. This is a **J-cut**.

## What you need

Use a recording of the interview and the material you want to show while the speaker continues talking. This can be another shot, a photograph or a scanned document. You need a video editor that lets you select picture and sound separately and move through the recording one frame at a time. Headphones help you check the sound.

Work on a copy. Check who may access the original recording and who may see the edited version. Make sure you have permission to use any additional material.

## Workflow

<a id="1-direct-a-short-interview"></a>

### 1. Select the passage and the insert

Review the complete question and answer. Identify the passage where an additional image would help the viewer follow what the speaker is saying. This image is called an *insert*. Record its source and, if known, when and where it was made.

If you are still recording the interview, keep the speaker’s face and relevant gestures in frame. Record the full answer before filming any additional shots.

<a id="2-find-the-pause-in-the-recording"></a>

### 2. Mark the cut points

Listen to the passage and mark the word or pause where you want the insert to begin. Mark where you want to return to the speaker. Watch the original picture between those points. If the speaker makes a gesture that clarifies the answer, adjust the cut so the viewer can see it.

### 3. Make two cuts with identical sound

Place the interview picture on video track V1 and the original sound on audio track A1. Lock A1. In version A, show the insert between the two markers without adding its sound. Duplicate the sequence. In version B, move the first picture cut a few frames later and leave the return to the speaker in place.

**With a roll tool**, replace the picture between the markers on V1 in version A. In B, select both sides of the first cut and roll it to the right. The shot of the speaker gains exactly as many frames as the insert loses.

**Without a roll tool**, keep the interview intact on V1. Place the insert above it on V2 in version A. In B, trim the left edge of the insert without moving its right edge.

The table shows a shift of twelve frames at 25 frames per second, or 0.48 seconds. The times are measured from the start of the sequence in **seconds:frames**. Use the timing and frame rate of your own recording.

| Picture cut | Version A | Version B |
|---|---|---|
| Cut to the insert | 04:00 | 04:12 |
| Return to the speaker | 08:00 | 08:00 |

<a id="4-screen-the-two-versions"></a>

### 4. Compare the two versions

Play both versions at normal speed, starting a few seconds before the cut and continuing past the return to the speaker. Check that the voice stays in sync with the speaker’s lips.

Compare each version with the original. Does the insert appear when its connection to the answer is clear? Does it hide a gesture or suggest a connection that the source does not support? If neither cut improves the passage, keep the original shot.

## Which trim do I need?

- **Roll** moves the boundary between two shots while keeping their combined duration fixed. In Media Composer, enter Trim Mode and select both rollers at the V1 cut. In DaVinci Resolve, use Trim Edit Mode and drag the centre of the video cut. If linked selection also picks up sound, temporarily disable it and restore it afterwards.
- **Slip** keeps both cuts in place and changes which part of the source plays between them. Compare [the dog jumping immediately at 06:08](https://youtu.be/sDaQF_UT1ZE?t=368) with [the original wait at 06:15](https://youtu.be/sDaQF_UT1ZE?t=375). The four frames in [the trim display at 05:43](https://youtu.be/sDaQF_UT1ZE?t=343) show the previous shot’s end, the selected shot’s start and end, and the next shot’s start.
- **Ripple** shifts later material on affected tracks. **Overwrite** replaces material at an existing position. [Compare both operations at 01:21](https://youtu.be/sDaQF_UT1ZE?t=81). After either operation, check what happened to the next line of dialogue.

## Output

Export the chosen version with captions. Keep the timecoded transcript and an edit log with the project. Record the source files, source timecodes, frame rate, tracks changed and permitted audience. Note why you chose the cut.

> Edit log · Version B, 25 fps. The first picture cut moved from 04:00 to 04:12 to keep a gesture visible. The return at 08:00 and the original audio stayed in place.

## Check yourself

- Step through the frames between the two cut points. In the table above, only frames 04:00–04:11 should differ. The pictures should match again at 04:12.
- Can someone using the transcript and log locate the full answer in the original recording and identify the source of the insert?
- Do the captions match the speech across both cuts? Describe relevant visual information for anyone who cannot see the picture.

## Common traps

- **Moving the whole insert.** If the return to the face moves too, undo and select the first edit point only.
- **Manufacturing a reaction.** A glance borrowed from a different answer can make the speaker seem to respond to something they never heard. Return to the continuous take.
- **Inferring intent from a viewer’s reaction.** A viewer’s response helps you revise the cut. A claim about the speaker’s intentions needs independent evidence.

## Sources

The handbook licence does not extend to the linked video.

- Avid, [Media Composer Editing Guide, 2022.x](https://resources.avid.com/SupportFiles/attach/Media_Composer_Editing_Guide_2022.x.pdf), pp. 678, 681–683, 687–689 and 691.
- Blackmagic Design, [The Editor’s Guide to DaVinci Resolve 20](https://documents.blackmagicdesign.com/UserManuals/DaVinci-Resolve-20-Editors-Guide.pdf), lesson 2, pp. 86–96.
- Oral History Association, [Oral History Best Practices](https://oralhistory.org/best-practices/), especially “Preservation” and “Access & Use”.

*The translation was prepared with AI assistance.*
