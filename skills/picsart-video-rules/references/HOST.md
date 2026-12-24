# How each interaction runs in Claude

How this host performs the five interactions in `picsart-video-rules`.

| Interaction | How |
|---|---|
| **ASK** | In Claude, the host's own question tool for any closed choice, a multi-select included, so the options show as buttons the user taps: `AskUserQuestion` in Claude Code, and in the Claude apps (claude.ai, the desktop and mobile apps, Cowork) the tool they offer for tappable options. `picsart_ask` instead (look it up as picsart-video-rules says before deciding it is absent) when the options are pictures (a look, a character), which those tools cannot show, and where neither tool exists. Never type options as a list in chat where any of them exists. One question per call unless picsart-video-rules allows two; 2–4 options each, the recommended one first with " (Recommended)" at the end of its label, and each option's `description` saying what it changes. `header` is at most 12 characters. A choice of several items (which shorts, which steps) uses `multiSelect: true`; more than four go as two questions in one call. A single pick from more than four keeps the four best, the recommended one included, and the user can name another under Other; when none can be cut, `picsart_ask` takes up to six. The tool adds an "Other" answer itself. A question for words (a message, a hook in the user's own words) is plain text, not the tool. Only when the host offers no such tool: one message with numbered options |
| **REVIEW** | The scene editor board the use case names. Where the app draws it, the user reviews there. The decision and the fallback are below |
| **SHOW** | The file itself, with one line on what it is, never only a link. A version built but not shown is not delivered; describing it is not showing it. Every export made for the user (a review's draft preview, the delivery) ends with the file shown plus one line on what changed since the version they last saw, except a draft that opens cold, which gets only the line REVIEW gives it until the user has replied; an export made only for your own checks (frames, a cold watch's draft) waits for its review. Its https URL is the result's `downloadUrl` where it has one, otherwise its plain `url`. In the Claude Code desktop app, download the result's https URL into the session's working folder and send it with `SendUserFile` (`display: "render"`), so it plays in the conversation; give the https link too. In claude.ai and the Claude desktop and mobile apps, the result card an export draws is the player: point to it, and add the https link. In the Claude Code terminal, or where no card is drawn, the result's https URL as a Markdown link on its own line. Never name a path on your own machine, not even beside the link |
| **SPEND** | In Claude, the host's own question tool (`AskUserQuestion` in Claude Code, the tappable-options tool in the Claude apps; else `picsart_ask`) whose question itself carries the quote: the amount in the unit the quote gives (credits, or US dollars for an API balance) ("About 40 credits. Go ahead?"), with no balance read before it, or, where no amount is known in advance, that it charges and that the amount is not known ("This charges; the amount is not known in advance. Go ahead?"). The app may fold the text written before a question, and on a phone the question can cover it, so a quote only there may never be seen. Its options, the same on every question surface: for a quote in credits, "Yes, go ahead", "Yes, up to N credits for this stage" and "No"; for a quote in US dollars, or none, "Yes, go ahead" and "No" alone, and no credit spend limit covers it. Never as a typed question ("Should I go ahead?"). Within a spend limit the user stated, no question: quote in one line, call, then say what it spent and what remains (picsart-video-rules, SPEND rule 3; a limit you proposed is extended by asking, never treated as the end of the task) |
| **DELIVER** | `picsart_scene_export`, then SHOW the file as above |


**A budget you proposed is a working budget, not the user's ceiling.** When the user picks the "Yes, up to N credits" option, N is your estimate of the stage total (the stage's calls), never the whole job; they agreed to it, they did not cap the work at it. Running out of it never ends the stage. Before the call that would cross it, ask to extend it, as an ASK with the quote in the question, from the quotes and running total in this conversation (no file is needed): what is spent of it, what is left to do and what it costs ("The 20 are spent. Two more exports need about 10. Extend to 30?"), with "Yes, extend to M credits" (M covering the rest of the stage) / "Finish within the N" / "Stop here". The extension runs as the first did. **A cap the user set in their own words is firm** ("at most 20", "no more than 20", "my limit is 20"; a number that may be either is a cap): before the call that would cross it, ask with the question tool, never as typed options, even when nothing fits inside it: what fits inside it first ("2 exports for 80, within your 100"), or "Stop here" first when nothing does, raising it only as a later option when the task cannot finish within it, once, never again after a no.

## What a board sends back

The scene editor and the other Picsart boards (the ones with a Lock, Approve or Send button) send
the user's decision as widget context, not inside the chat message. When the user's message
announces a decision ("sent it back", "locked", "approved"), read it before you reply: if a
`read_widget_context` tool is available, call it; otherwise it is in the message. Never ask the
user to repeat, re-click, describe or paste it. Only if neither carries it, say so in one line and
ASK the one thing you need, with the options the board offered. A board's first tool result is a
preview, never an approval.

The editor's approval comes as its `approved` verdict (the Approve button) or as a chat message.

## Work to read before a question

The Claude apps fold text written between tool calls into a short summary, and on a phone a
question can cover the text above it. So a script, story, plan or list of ideas the user must read
to choose is never written just before ASK or a board in the same turn. Where the app offers a tool
that sends the user a message in full (`SendUserMessage`), send the work with it, then ASK or open
the board. Otherwise end the turn with the work as your last message, closing with one line on how
to go on ("Reply OK, or tell me what to change"). The user's reply is the answer: OK approves the
work, a note changes it. Then ASK or open the board for what is still open, as the step says.

## When a board is not drawn

If a board other than the editor errors twice, or the user says they cannot see it, carry its
decision in text: show what the board would have shown (the pictures as links, the shot list as a
table, the candidates with their trade-offs), then ASK with the board's own choices.
The gate still holds; only the surface changes.

## When the editor is not drawn

The Claude Code terminal may not draw the editor. If the call errors twice, or the user says they
cannot see it:

1. export a preview of the scene with `picsart_scene_export` and SHOW it as above;
2. show the frames from `picsart_scene_contact_sheet` at the moments the use case checks;
3. ASK what to change, with the questions the use case's REVIEW line names as options, for
   example "The pacing" / "The words" / "The look" / "Ship it as it is". "Ship it as it is" is the
   approval.

A preview exported here is a draft. Export the approved version again to DELIVER.

## Looking at an image

To see an image, or what a video shows, call `picsart_scene_contact_sheet`. It is free, and its
result shows you the frames as one sheet image. An image: `media` set to its URL. A video, or a part
of it: `media` set to its URL, with `times` set to the seconds you need, at most 8 per call. If no
picture reaches you (`sheet` is null), say that you did not look, as `picsart-video-rules` says.
Look at frames only through the sheet image the tool returns; never open, download or fetch a frame's
`url` yourself, since it cannot be reached from here. For a closer look, call `picsart_scene_contact_sheet`
again with one moment in `times` and `resolution` set to the scene's `composition.width` and
`composition.height`, so the sheet shows it larger. The preview is capped: a check needing native
pixels, such as small placement or edge detail, stays unchecked; name it as unchecked.

## Running a skill's script

A skill's text says to run `python3 scripts/<name>.py`. Run it with the `Bash` tool, from the
skill's own folder: the base directory Claude Code names when it loads the skill. Give the input as
a file in the session's scratch or working directory, not inline.

If `python3` is missing, say so in one line, then go on with the Picsart tools, as picsart-video-rules
says for the user's computer. On a Mac without Apple's command line tools, `python3` offers to
install them: tell the user what that is, and carry on with the Picsart tools unless they choose
to install it.

## The critics and the challenger as agents

Each review runs with a fresh reviewer that has not seen the work. When an agent by one of these
names is in your list of agents (`critic-roots`, `critic-radical`, `critic-interface`,
`critic-story`, `critic-growth`, `critic-art`, `challenger` or `qc-inspector`; a plugin's name may
come before a colon, as `picsart:critic-art`), start it with the `Agent` tool by that name, and start the
six critics in one message so they run in parallel. Each instruction holds only the inputs the
quality-review skill names, as file paths in the session's scratch directory or as links. Each
agent returns its JSON note. When no agent has that name, run each from its brief in the
quality-review skill, `references/agent-<name>.md`, as the quality-review skill says.

## When the upload is not drawn

If the user says they cannot see the upload, ask for a link to the file or the name of a file in
their Picsart Drive, and bring it in as picsart-video-rules's Asset URLs say. A file that is only on their
computer can come in only through the upload; say so plainly.
