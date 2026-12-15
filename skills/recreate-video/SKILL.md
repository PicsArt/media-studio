---
name: recreate-video
description: Rebuild a reference video as an editable animated scene with its layout, timing and motion, with the user's own photos and text. Use for "make a video like this one", "recreate this ad", "reuse my own ad" or "copy this animation". Commands /swap-ad-content. Not for editing the user's own footage, nor a video from a description alone.
metadata:
  uses: reference-fragment-matching, motion-tracking-from-video, asset-audit, motion-review, scene-building-basics, quality-review, speech-aware-cutting
  optional: asset-audit, motion-review, speech-aware-cutting
  title: Recreate a video
  short-description: Rebuild a reference video with your own photos and text
  argument-hint: '[reference video, your photos and text]'
  starter-prompt: Recreate this reference video with my own photos and text.
argument-hint: '[reference video, your photos and text]'
---

# Recreate a video

When you read `picsart_scene_capabilities` or the recipe index (`picsart_scene_recipe` without `name`), give `useCase: "recreate-video"`: the answer leads with what this job reads and names the rest in one line.

A reference video is flat pixels: nothing in it says how it was made. This use case measures it,
fragment by fragment, and rebuilds it as a scene the user can edit, with their own content. The
result reproduces what the viewer sees, not the original project.

Read picsart-video-rules first. One job: a reference video in, an editable scene that matches it out.
Measuring and checking go as reference-fragment-matching says, with no SPEND gate.

Before acting on a stage, load the skills in its row that apply to this job, also when the work resumes there.

| Stage | Gate | Skills |
|---|---|---|
| 1. Take the reference in | ASK | — |
| 1b. Map the content to the reference's slots | ASK | — |
| 1c. Where the decorations come from | ASK, SPEND | — |
| 1e. Swap the brand | — | — |
| 2. Read it and check the scope | — | reference-fragment-matching |
| 3. The fragment plan | ASK | reference-fragment-matching |
| 4. Measure each fragment | — | reference-fragment-matching, motion-tracking-from-video |
| 5. Build each fragment | — | reference-fragment-matching, asset-audit, scene-building-basics |
| 6. Check each fragment | — | reference-fragment-matching, motion-tracking-from-video, motion-review, quality-review |
| 7. Join the fragments and lay the sound | SPEND | reference-fragment-matching, scene-building-basics |
| 8. The user reviews | REVIEW | — |
| 9. Deliver | DELIVER, ASK | — |


## 1. Take the reference in

ASK (with the question tool `references/HOST.md` puts first for your host, where it names one; otherwise, for any closed choice, a multi-select included, so the options are buttons the user taps, the recommended one first: options that are pictures with `picsart_ask` on every host that has it, found as picsart-video-rules says, so each picture shows beside its choice, and where its card cannot be shown or the call errors, with the host's own choice tool when it holds every option in one question (request_user_input takes at most three, AskUserQuestion four), each picture linked in the text before it, otherwise one numbered list that links every picture; any other choice on ChatGPT and Codex first with `picsart_ask`, found as picsart-video-rules says, then their own choice tool, such as request_user_input; on any other host with its own question tool, such as AskUserQuestion, then `picsart_ask`; only where all fail, the options numbered in one message; in unattended pace, never ask: write it to the project record's openDecisions with the answer you assumed, as picsart-video-rules says) for what is missing, in one question, with every file in one upload panel, as picsart-video-rules
says (Asset URLs):

- **the reference video**;
- **which part**, when it is longer than the part they want: a start and end time;
- **their own content** for the places the reference shows photos, clips, logos or text. When they
  name a folder or file of theirs, find it first (on their computer, as picsart-video-rules says
  under The user's computer, or in their Drive) and map from what is there. Only when they have
  none, and say so, the scene gets plain stand-ins in each of those places: a colour box of the same size, and the text
  the reference shows. Never the reference's own pixels, as the reference-fragment-matching skill says;
- **whether the reference is theirs**: their own template, ad or video. It decides the sound (below)
  and where the decorations can come from (stage 1c).

**The sound.** When the reference is theirs, its soundtrack is the default: it is laid under the
recreation from the hosted reference in stage 7. When it is not, the reference's music is someone
else's: offer no sound,
or the user's own music, received with `picsart_drive_upload_ask` (`accept: 'audio'`).

**The words.** When the reference speaks, its lines come from a timed transcript: the one the
user gives, when they give one, else `picsart_media_transcribe` with word times, before any line is
written. When the reference is theirs, that transcript is the script, written out at once: each line keeps its words and its start time, and only what the user
named changes (a name, the brand, swapped as stage 1e says). A swapped name is chosen to fit the line's time, and a line that
grows past its slot is said back to the user, never fixed by stretching the video. When the
reference is not theirs, its speech is someone else's: the script is the user's own, written to the
same beats and times, as edit-footage's remix job says, when it is among your skills.

**Close stage 1 with the brief and the scope.** Before anything is measured, write the brief in three
short lists: what the user **said**, what you **read** off the reference, and what you **assumed**.
Then the scope, one line with its slots: "Locked: what stays as it is; rebuilt: what I rebuild;
stand-in: what stays a placeholder; brand: whose brand it shows".
Ask the next real decision before starting, with the brief and the line in it: which part, a
missing file, never a yes on its own (picsart-video-rules, Asking).
Every question stage 1 asks carries the brief and the
line, the first included, whatever else it asks (which part, a missing file): a missing answer is an
assumption until the user gives it, and an answer that changes the scope shows the line again. A choice another stage settles about the scope
(what stays locked, stand-in, the brand) is a line of this one question, never an ask of
its own.

**The lock list.** By default the reference's line order, every line's duration and its edit (cuts,
shot order, shot lengths) are locked, and its script too when the reference is theirs (above): only what the user named changes (a
name, the language, the brand, swapped as stage 1e says).
Write the lock list into the project record before any build, with
what the user unlocked. A length note from a prompt compiler, a model or
the user's last try (a minimum or maximum line length) never changes a line on its own: do not pad,
merge, group into one take, reword, speed up or slow down a line, or stretch a take or a shot, to
meet it. Say back the note and the lines it hits, with the choices (their own
wording, a line left as it is), as above. Any other change, however
small it seems (a rewritten line, a shorter shot, a dropped beat, a spoken change carried into on-screen text), is never made by default, listed among the changes, offered as "unless you
say no" or "I'm assuming yes", or made and reported after: it is a question, with its reason, in the scope line of "Close stage 1 with the brief and the scope",
answered with that one question, never asked on its own. A lock change found later (a beat stage 2
cannot rebuild) is asked where it is found, as stage 2 says. In unattended pace a lock change is a
blocking `openDecisions` entry, never assumed; express pace never takes one as a recommended answer, it stays a question. A name or line changed in speech is not changed on screen unless the
user said so, and never assumed: on-screen text that would change is a question in that scope line,
recommended kept as it is. Under each line replaced in speech, the reference's soundtrack, music included, is cut out
(stage 7): say so among the changes.

## 1b. Map the content to the reference's slots

Take stage 2's sheet of stills now and list the reference's content slots: each place
it shows a photo, a clip, a logo or a block of text, in order. Match the user's content to them.
When something does not fit, ASK (with the question tool `references/HOST.md` puts first for your host, where it names one; otherwise, for any closed choice, a multi-select included, so the options are buttons the user taps, the recommended one first: options that are pictures with `picsart_ask` on every host that has it, found as picsart-video-rules says, so each picture shows beside its choice, and where its card cannot be shown or the call errors, with the host's own choice tool when it holds every option in one question (request_user_input takes at most three, AskUserQuestion four), each picture linked in the text before it, otherwise one numbered list that links every picture; any other choice on ChatGPT and Codex first with `picsart_ask`, found as picsart-video-rules says, then their own choice tool, such as request_user_input; on any other host with its own question tool, such as AskUserQuestion, then `picsart_ask`; only where all fail, the options numbered in one message; in unattended pace, never ask: write it to the project record's openDecisions with the answer you assumed, as picsart-video-rules says) one question about it and recommend an answer:

- **a different count**: 4 clips for 3 photo slots, or 3 photos for 5 slots: which to drop, or which
  slot repeats;
- **a still where the reference has video**: hold the still, or give it a slow push;
- **a different shape**: a portrait photo in a landscape slot: crop to the slot, or fit inside it.

A slot the user sent nothing for is filled from their files or a plain stand-in,
never cut from the reference, even when the reference is theirs: that choice is a question in the stage 1 scope line,
never listed as a change or assumed.

## 1c. Where the decorations come from

Decorations are what is not content: stickers, doodles, badges, shapes, frames. ASK (with the question tool `references/HOST.md` puts first for your host, where it names one; otherwise, for any closed choice, a multi-select included, so the options are buttons the user taps, the recommended one first: options that are pictures with `picsart_ask` on every host that has it, found as picsart-video-rules says, so each picture shows beside its choice, and where its card cannot be shown or the call errors, with the host's own choice tool when it holds every option in one question (request_user_input takes at most three, AskUserQuestion four), each picture linked in the text before it, otherwise one numbered list that links every picture; any other choice on ChatGPT and Codex first with `picsart_ask`, found as picsart-video-rules says, then their own choice tool, such as request_user_input; on any other host with its own question tool, such as AskUserQuestion, then `picsart_ask`; only where all fail, the options numbered in one message; in unattended pace, never ask: write it to the project record's openDecisions with the answer you assumed, as picsart-video-rules says) once, for all of
them, with a recommendation:

- **cut from the reference**, recommended when the reference is theirs, as reference-fragment-matching
  says: decorations only, offered as the recommended answer, never as "unless you send
  replacements";
- **redrawn as vectors** from the stills: the only route when the reference is not theirs;
- **the user's own artwork**, a cut-out PNG or SVG they send with `picsart_drive_upload_ask` (`accept: 'image'`);


## 1e. Swap the brand

When the brand is one of the things the user named as changing, or the ad is for a different
product than the reference's (the user's app, not the one the reference sells), the recreation
copies the reference's motion, never its brand. Before anything is built, gather the real brand,
and never draw it from memory:

- **the brand kit**, when the Brand Kit tools are offered: list the user's kits and read the
  brand's, for its logos, fonts and colours. Without them, the user's own files do the same;
- **the logo, the name and the icon**: the real logo as an image, the app's name spelled as its
  store listing spells it, and the app icon from that listing;
- **the real screens**: the app's UI from the brand's own promos or its store screenshots, never an
  invented one;
- **the store badges**: the official artwork, placed as images, for each store the app is listed
  in and only those. Never redraw a badge from shapes and text: its star, its glyphs and its
  alignment break.

Do this while stage 1 is open, so it adds no question of its own: what the kit lacks joins stage
1's one upload panel, and the brand is named in stage 1's closing scope with the rest ("the brand
becomes Picsart: its kit, logo and name"). Then list the reference's elements that belong to its
own product and must be replaced: its logo reveal, its UI, and any signature transition (a ring
that turns into its logo). Each gets the brand's own version, or a plain move in its place: a
signature transition is never kept with the new logo in it, since viewers still read it as the
source brand. The list also holds every spoken line that names the source brand, on camera or off,
the user's own ad included. Each is a changed line, replaced by the user's own recording of it or a
take they supply,
and stage 7 cuts the reference's soundtrack out over its span. Keep this list, with the time span
of each replaced logo reveal and transition, in the project record: the critic panel gets it with
the source stills (quality-review).

## 2. Read it and check the scope

`picsart_media_probe` on the reference for its size, frame rate and duration, and a sheet of
stills across it with `picsart_media_video_stills`. From the stills, decide whether it is within
what reference-fragment-matching can rebuild. Live action inside the layout (a person, a product
shot) is slot content, not a reason to stop: it comes from the user's footage, or takes the
stand-in stage 1 says.
When a part is truly out of reach, say what of it can and cannot be rebuilt, and stop unless the
user still wants the rest.

The recreation keeps the reference's frame, because every size and position is read in its pixels.
When the user asked for another ratio, say so here: it is built in the reference's frame, and a
reframe of the export to their ratio is offered at the end.

## 3. The fragment plan

Split the reference and take the global census as the reference-fragment-matching skill says.
Take its slot census too (`references/slot-census.md` there): what each insert, seam, caption and
end card does.
Then show the user the plan in plain words:
the fragments in order, each with its window and what happens in it, and the elements that recur.
ASK (with the question tool `references/HOST.md` puts first for your host, where it names one; otherwise, for any closed choice, a multi-select included, so the options are buttons the user taps, the recommended one first: options that are pictures with `picsart_ask` on every host that has it, found as picsart-video-rules says, so each picture shows beside its choice, and where its card cannot be shown or the call errors, with the host's own choice tool when it holds every option in one question (request_user_input takes at most three, AskUserQuestion four), each picture linked in the text before it, otherwise one numbered list that links every picture; any other choice on ChatGPT and Codex first with `picsart_ask`, found as picsart-video-rules says, then their own choice tool, such as request_user_input; on any other host with its own question tool, such as AskUserQuestion, then `picsart_ask`; only where all fail, the options numbered in one message; in unattended pace, never ask: write it to the project record's openDecisions with the answer you assumed, as picsart-video-rules says) once whether it is right. A fragment the user merges, splits or drops changes the plan before
any measuring starts.

**The plan is the project record.** Where the host gives you files, keep it as `recreation.md` in
the working folder, with the beat tables, the boundary records and every check; otherwise keep it
in the conversation. Update it whole as each fragment lands.

## 4. Measure each fragment

The census and the measured beat table for each fragment, as reference-fragment-matching says, each
kind of change on its own route there, with the tracking done as motion-tracking-from-video says.
Start every job a fragment needs before following any.

## 5. Build each fragment

Build it as reference-fragment-matching and scene-building-basics say, from the beat table only. A beat with no
measured row is not built: measure it first.

## 6. Check each fragment

Check it against the reference as reference-fragment-matching says, and check the scene as
quality-review says. The fix rounds are picsart-video-rules's.
A fragment that still misses after them goes on, and its gap goes into the plan in plain words
("the card docks 0.2 s late"), unless the gap moves a locked cut, shot length or line timing: then
it is a lock change, settled as the lock list says before the join.

## 7. Join the fragments and lay the sound

Join them and check the whole clip as reference-fragment-matching says (`references/seams.md` there).
Then lay the sound decided in stage 1. The reference's soundtrack goes on an audio layer, as
scene-building-basics says, starting where the chosen part of the reference starts, so its cuts land
where the reference's did, and check the cuts against its beats as the `reference-fragment-matching`
skill says (`references/seams.md` there).
Where a take speaks a line in place of the reference's, a take the user supplied included, the take's
own audio plays it, and the reference's soundtrack is cut out over that line's span; a replacement
off-camera line (a voice line, or a take's audio alone) is laid and cut the same way, so a replaced
name is never heard under the new one and no voice doubles. The music under that span goes with it:
say so in the review.
The user's own music goes on an audio layer too, as scene-building-basics says.

**Then compare the whole clip with the reference** before anyone sees it, second by second, as
reference-fragment-matching says (`references/whole-clip-diff.md` there), and fix its gap list.
The per-fragment checks passing is not enough: they never see a wrong action or a missing reveal.

## 8. The user reviews

REVIEW the whole scene, as picsart-video-rules says, only after the whole-clip comparison of stage 7
has run, or found its frames could not be seen. A draft that opens cold (the record holds a `viewerTrack`) opens with its length
alone, with no change, note or status before the user's reply; its after-watch questions are the cold watch's, never asked. Once the user has replied, or with the REVIEW when it does not open cold, in one
or two sentences: what matches, and any gap still open on its gap list, in plain words, never a score.
When the frames could not be seen, that comes first, as the comparison says. End the turn with that line, the length and
one line saying the editor opens when they reply, and open it when the user replies, never before; where the app offers a tool that sends the user a message in
full (`SendUserMessage`), send them with it and open the editor in the same turn; in a draft that opens cold too: there, one line naming the unchecked seconds comes before its length,
with nothing about what is in them. Give each note in the project
record's `notes` not fixed before this version one line with why, as picsart-video-rules' rule 11 says.
Each change the user asks for goes into `notes`, goes back to the fragment it lives in, and through
its check again.

## 9. Deliver

DELIVER as picsart-video-rules says.
When the user asked for another ratio, ASK (with the question tool `references/HOST.md` puts first for your host, where it names one; otherwise, for any closed choice, a multi-select included, so the options are buttons the user taps, the recommended one first: options that are pictures with `picsart_ask` on every host that has it, found as picsart-video-rules says, so each picture shows beside its choice, and where its card cannot be shown or the call errors, with the host's own choice tool when it holds every option in one question (request_user_input takes at most three, AskUserQuestion four), each picture linked in the text before it, otherwise one numbered list that links every picture; any other choice on ChatGPT and Codex first with `picsart_ask`, found as picsart-video-rules says, then their own choice tool, such as request_user_input; on any other host with its own question tool, such as AskUserQuestion, then `picsart_ask`; only where all fail, the options numbered in one message; in unattended pace, never ask: write it to the project record's openDecisions with the answer you assumed, as picsart-video-rules says) after it whether to reframe the export to it with
`picsart_media_reframe_video`.
