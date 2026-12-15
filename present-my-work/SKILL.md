---
name: present-my-work
description: Create, revise, or rehearse editable Google Slides presentations from project work, research, or conversations. Use for a deck, presentation visuals, speaker notes, or a slide-by-slide rehearsal.
---

# Present my work

Build a talk the presenter can deliver in their own words. The audience should understand what happened, what the evidence supports, and where uncertainty matters.

## Design the talk

Use the conversation and artifacts the user identifies. For revisions, start from the current slides and notes. Preserve the presenter's wording where they have supplied or rehearsed it. Use their audience and time limit. If the audience is unspecified, assume colleagues who know the field and are new to the project.

Open with a situation the audience can picture. Introduce what a system does before showing its commands or acronyms. For research, start with the question and the comparison that could answer it. Carry a realistic example across slides when it helps. Give the example workload its own name, and distinguish agents by their tasks when they share a model. Keep actors, tasks, and timing consistent. State any jump in time or change of active session.

Decide what each slide should let the audience explain. Use a table for distinctions, a branching flowchart for a decision, aligned timelines for overlap, paired histories for message routing, or a chart for a measured comparison. Title the slide with the concept or decision. Put the concrete example in the visual or subtitle, and use established terms consistently across slides.

Show the main workflow and give supporting features space in proportion to their role. Make the architecture and control boundaries visible. If an agent proposes an action and deterministic code validates and executes it, name both and show where the decision is enforced. Use the current system design and assign each failure to the layer where it happens. For example, a headset dropout can interrupt audio while a local connection remains healthy. A lost acknowledgment on the local connection can leave delivery uncertain.

When closing an architecture or design talk, pair each component shown in the architecture with an observable pass-or-fail definition of done. Assign each check to the component that owns it. Include a build sequence if the user asks for one.

## Finish the demonstration

Trace a supported input from the starting situation through the decision to what the user sees or hears. Show what happens to concurrent work. Carry the final action through to its outcome in both the visual and the notes.

For example, a print dashboard pauses shipping labels after the current label finishes. End the visual and narration on “Paused at 12 of 40” and show the separate invoice printer continuing. The pause button alone leaves the behavior unexplained.

For an uncertain or failed outcome, show what the user learns, what the system does next, and how the user can recover. Keep simulated outcomes and plans distinguishable from observed replies, runs, and measurements. For research, connect the observed result to the decision it supports and keep any unresolved comparison visible.

## Write and rehearse the notes

Write the spoken portion in first person and follow the visual in the order the presenter would point to it. Set the scene and explain the rule that makes the situation matter before introducing raw inputs. Explain the consequential choice using natural language. Keep narration on the workflow shown. Include limitations that affect the conclusion, and raise fixable design issues with the presenter outside the talk.

After the spoken script, use **Rehearsal question**, **Presenter reference**, and **Sources** as needed for practice, Q&A, detailed assertions, and evidence. Ask a specific rehearsal question where understanding matters and attach relevant links or source references.

When asked to present or repeat a slide, use the latest saved or explicitly supplied notes. Read only that slide's spoken script in the presenter's voice, then wait for the next cue. Answer rehearsal questions directly. When revising, update the affected visual and script together, then check continuity with adjacent slides.

Read the notes aloud against the rendered slide. Review the visual and script independently to check whether each carries the audience from the setup through the outcome. Look for missing branches, ambiguous actors, stale behavior, mismatched labels, off-slide narration, promotional phrasing, and claims beyond the evidence.

## Create or update the Google Slides deck

For rehearsal, critique, or a text-only draft, deliver the requested output. For new decks, create an editable native Google Slides presentation using an authorized Slides or Drive integration or a signed-in browser. For revisions, update the existing deck and preserve unrelated slides and notes. If using a PPTX import, include notes in the source and verify they survived conversion.

Use the destination the user names. Place the presentation in the specified Drive folder when appropriate. If the user names a Drive project, create the deck in Drive and add it as a project source. A project ID cannot serve as a folder parent. [Google Drive projects](https://support.google.com/drive/answer/16684520)

In the browser, enter notes in the speaker notes pane. For API updates, read the slide's notes page, update its `speakerNotesObjectId` shape, and read back its text. [Google Slides speaker notes](https://developers.google.com/workspace/slides/api/guides/notes)

Reopen the native deck and verify the order, readable layout, and saved notes. If a Drive project was requested, confirm the same deck appears in its sources. If that step fails, keep the created deck and retry adding it without creating another copy. Return the direct deck link. If a creation or edit is blocked by Google access, preserve the available draft and identify the connection or permission needed.
