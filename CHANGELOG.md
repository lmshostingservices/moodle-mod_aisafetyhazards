# Changelog

All notable changes to mod_aisafetyhazards are recorded here.

## [v1.0.29] - 2026-12-08

### Changed
- "AI voiceover" is now on by default for new sites, because the LMS Labs speech service is live. Existing sites keep the setting they have. A clip is made only when a teacher asks for it, or when AI Course Builder builds a course with "Pictures and voiceover" (included in the price shown before the build).

## [v1.0.28] - 2026-12-01

### Added
- AI Course Builder: when the course has "Pictures and voiceover" and AI voiceover is switched on for this site, each scene gets its voiceover (each hazard and its controls), included in the price shown before the build. A scene that needs more clips than were priced is left for the teacher, so the charge is never more than the approved price.

### Fixed
- Two text fields in the database schema had an empty default, which Moodle's own install checks reject. The schema now matches what Moodle already creates, so nothing changes on existing sites.

## [v1.0.27] - 2026-11-11

### Fixed
- AI Course Builder now makes each scene's picture after drafting its text, as the editor does. Before this, a built scene had no picture, so learners saw "Your teacher is still preparing this activity". The Course Builder price is 10 credits (5 for the text and 5 for the picture).
- A draft the service cannot make valid, or a brief outage, can be retried automatically. Nothing is charged for a failed draft.

## [v1.0.26] - 2026-11-11

### Fixed
- AI Course Builder scenes are set in the course's own workplace (its subject, level and lesson), not in Construction, the form's default industry.
- A lesson that is not about safety still gets a scene: the request asks for the safety hazards that arise while doing that lesson's work. Before this, the service rejected scenes for those lessons.

## [v1.0.25] - 2026-11-10

### Added
- AI Course Builder adapter. AI Course Builder can now build Safety Hazards activities, using the existing priced, idempotent scene-draft request and native safety-scene storage. (The adapter work from 1.0.23 and 1.0.24, which was never released, is included.)
- Course Builder outcomes come from the lesson's outcomes, then the course outcomes, then the source text. Before this, every Course Builder job failed.
- When AI scene drafts are off or the site is not connected, AI Course Builder shows "Needs setup" instead of offering a tool that would fail during the build.

## [v1.0.22] - 2026-10-29

### Changed

- Replaced the shared people icon with a safety hard hat in Moodle's activity chooser and course activity icon. AI Soft Skills keeps its existing icon. No activity behaviour, settings or pricing changed.

## [v1.0.21] - 2026-10-24

### Fixed

- The set-up screens and the learner's page now agree on which scenes are ready. Some older scenes have no Reduce or PPE answers for a hazard that can be eliminated. Learners can play these scenes, and step 6 now shows "Plays now, but needs Reduce and PPE answers" instead of "Hazards not complete". Finish counts them as ready and lists them separately so the teacher adds the answers. Resume also opens step 6 for them. Both screens now use one check, `manager::hazards_state()`.
- Corrected the step 3 help text ("Use your own text"). It had been copied from AI Soft Skills. It now describes what a Safety Hazards scene contains and points to step 6. The two "listen first" messages now say "answers" instead of "responses".

## [v1.0.20] - 2026-10-19

### Added

- The voiceover can read each step's question as the step starts, for example "Step 3. How can the risk be lowered?". After an elimination, it reads the "if the elimination is not approved" wording. There is a new "Each step's question" option under "Voiceover reads", and the upgrade turns it on for existing activities. Each wording is made once per scene in Set up → Voiceover at the usual voiceover price, and nothing is made automatically. These clips come after all existing clips, so no clip that has already been made changes place.
- The current step card (Name it, Eliminate, Reduce or PPE) now catches the eye: it breathes in its step's colour, a light sweeps across it, and its icon beckons. The numbered hazard spots on the picture send out rings instead, so the two look different.

### Changed

- Nothing on screen moves while a voiceover plays. When a voiceover explains an answer, the step stays on screen with that answer marked, and the answers and buttons wait until it ends. Only then does the player move to the next step, the finished-hazard box or the next scene. This also applies to Study's "Show the answer" and "Next" button, and to the step questions. If the voiceover is stopped or fails, the player moves on straight away. A small sound-wave line shows that the player is waiting. Docked feedback also stays up until the voiceover ends.
- The finished-hazard box lists every answer chosen, one under another, instead of the first answer and "+2". If the panel is too low, each answer takes one line. Only when there is still not enough room does the box fall back to the first answer and "+n".

## [v1.0.19] - 2026-10-19

### Fixed

- Restore the required narration-completion lock for tap, drag, keyboard answers, row completion and the new Study controls. Stopping playback or an audio failure does not unlock answers. Retry saved narration without another generation charge. Scenes without narration remain usable.
- Preserve the 1.0.18 Study flow, mandatory Reduce and PPE rows and compatibility with older scenes and attempts.

## [v1.0.18] - 2026-10-19

### Fixed

- Study no longer stops after Eliminate. Every hazard goes through all four steps, even when the right answer eliminates it, because the elimination may not be approved. Older scenes may have no Reduce or PPE answers for an eliminated hazard. Study still shows those steps, with "No answers have been written for this step yet", and the editor warns the teacher.
- A scene can no longer be saved, imported or drafted without Reduce and PPE answers for every hazard, including hazards that can be eliminated. The setup checklist now lists older scenes like this as incomplete, so the teacher can add the missing answers. Learners can still play these scenes in the meantime.
- In Practice, the step cards of an older empty row now say "No answers yet" instead of "Nothing to choose".
- Answers that a teacher adds after a learner has started an attempt now appear in that attempt. They are placed after the existing answers. Before, an attempt only showed the answers that existed when it started.

## [v1.0.17] - 2026-10-19

The release pipeline already holds a different 1.0.16 build, so these changes ship as 1.0.17.

### Changed

- Study is now a guided walkthrough. Each hazard goes through every step in order: Name it, Eliminate, Reduce, then PPE. At each step the answers are shown without ticks or crosses. The learner can tap one as a guess, then presses **Show the answer**.
- Revealing a step ticks the right answers and crosses the wrong ones. A card lists each right answer with its control level, its effect on likelihood and consequence, and why it is right. The gauges then drop once.
- The one large button in the hazard card names the next action each time: **Next: Reduce**, **Next: PPE**, **Finish this hazard**, then **Next: Hazard 2**. The separate "Show the next answer" button in the footer has been removed.
- After an elimination, Study asks the Reduce and PPE questions for the case where the elimination is not approved, as Practice and Test do.
- Practice and Test are unchanged.

## [v1.0.15] - 2026-10-17

### Fixed

- Keep the learner attempt-history table inside a keyboard-accessible horizontal scrolling region on narrow screens, rather than widening the entire page.

## [v1.0.14] - 2026-10-16

### Changed

- When there is no room for the feedback under the answers, it now shows over the bottom of the picture, not over the step cards. As before, it closes by itself after a while, or with ×.

## [v1.0.13] - 2026-10-16

### Fixed

- In a test, "Done with this row" for PPE was accepted before the Reduce row was finished, if the request was sent directly. It now follows the same order as the labels: eliminate, then reduce, then PPE. The player never offered this.

## [v1.0.12] - 2026-10-16

### Changed

- Every hazard goes through all four steps (name it, eliminate, reduce, PPE), even when the right Eliminate answer removes it. The company may not approve the elimination, so learners still choose the controls and PPE that keep people safe.
  - After an elimination, the questions read "If the elimination is not approved, how can the risk be lowered?" and "… what PPE is needed?".
  - The risk card shows "Eliminated", and below it the risk if the elimination is not approved, which the right controls and PPE keep lowering.
  - Scores and results count the Reduce and PPE answers of eliminated hazards too.
- The AI assistant prompt now asks for full Reduce and PPE rows for every hazard.
- The scene editor warns when an eliminated hazard has no Reduce or PPE answers.
  - Older scenes without them still play: those steps show "Nothing to choose".

## [v1.0.11] - 2026-10-16

### Changed

- The step cards under the picture no longer have a coloured line along the top. Each card keeps its thin, light outline in the step's colour.

## [v1.0.10] - 2026-10-16

### Changed

- On screens with room, the risk has its own card under the hazard card, in the same style. It shows the gauges and the matrix in large, plus the risk rating, and is sized to the space beside the picture. On short screens the risk stays in the footer.
- Feedback shows under the answers whenever the hazard card has room for it. It moves over the step cards only when it would otherwise make the answers scroll.

## [v1.0.9] - 2026-10-16

### Changed

- New learner flow: one hazard at a time, in order. Name it, eliminate, reduce, then PPE, and only then "Next: Hazard 2". The four steps are cards under the picture. They tick off as they are done, and slide left to the next hazard's cards.
- The step being worked on is a coloured question with lettered answer buttons. Right answers get a drawn tick, wrong ones are crossed out, and in Practice dots show how many right answers are found.
- The hazard to work on bounces on the picture, sends out rings and shows "Hazard n is here". Only that hazard's name is shown on the picture.
- A start-up pop-up for each mode shows the four steps as icons and how the mode is marked.
- Game feel:
  - praise after a right answer, with a streak count;
  - a "Great job!" pop-up with the risk cut, stars and confetti when a hazard is done;
  - a "Scene complete!" pop-up at the end of a scene;
  - new sounds when a card moves on, when the cards slide to the next hazard, and when a hazard is done.
- A done hazard shows a summary of its four steps as small cards, with the risk cut and the Next button.
- The gauges, the matrix and "Risk removed" now sit in the slide's footer. The side panel is kept for the question and its answers.

### Fixed

- The slide never goes below the fold.
  - The picture's size is now measured from the screen, not guessed: the screen height less Moodle's top bar, the title, the step cards and the footer, with 16px kept free above and below.
  - Full screen uses the whole screen with 16px around it.
  - The layout follows window resizes and the course drawer opening or closing.
- The slide keeps the same height from answer to answer, so the page no longer jumps as feedback comes and goes.
- A short page could not scroll the slide up under the top bar. The player now adds the missing space.
- On short screens the step cards, the header and the question are compact. The feedback then shows over the step cards and closes after a while, or with ×.
- Long scene descriptions show two lines with a "More" button. Long answers get a wider side panel.
- If a list of answers is still too long, only that list scrolls. "Done with this row" and "Next: Hazard n" always stay in view.
- On narrow windows the slide stacks into one column, with nothing wider than the screen.

## [v1.0.8] - 2026-10-15

### Fixed

- Clicking several labels of a row quickly (for example two elimination labels) showed an error dialogue ("That label is already placed"): once the first right label finished the row, the others were still sent. Labels that a label before them has made unnecessary are no longer sent, and a label that cannot go there now gets a short note in the feedback instead of an error.
- The feedback under the picture is as wide as the picture; the side panel no longer pushes it down.

## [v1.0.7] - 2026-10-15

### Fixed

- New pictures appear on their scene card as soon as each one is made, with no page refresh: the card (with its hazard spots and buttons) and the step's Next button are redrawn in place. When every missing picture is made, the step says so.
- Scene titles with "&" showed as "&amp;" on the scene cards, the reports and the requests list.

## [v1.0.6] - 2026-10-15

### Fixed

- Pictures seemed to take minutes. While LMS Labs made a picture, the request kept the teacher's Moodle session locked, so every other request from the teacher (other pages, the next picture, "Check again") waited in line behind it. The session is now released before LMS Labs is asked, for pictures, drafts, voiceover and "Check again".
- "Create missing pictures" now makes two pictures at a time (each its own request), so a lesson's pictures are ready in about half the time.

## [v1.0.5] - 2026-10-15

### Fixed

- "Create picture" and "Create missing pictures" showed "TypeError: create(...).finally is not a function" as soon as the request was sent, and the button kept counting. The picture request itself was sent and handled normally; only the page lost track of it. The button now waits for the answer and shows it.

## [v1.0.4] - 2026-10-15

### Changed

- The label box now sits under the picture in every mode, so nothing covers the picture. The picture is a little smaller to make room, the scene title and task sit in one compact block, and the side panel with the gauges and the risk matrix takes the space left (the matrix grows up to 340 pixels, also in full screen).

### Fixed

- A label clicked or dragged while the previous one was still being marked was ignored, so some answers seemed slow or did nothing. Every label now shows "checking" at once and is marked in order.

## [v1.0.3] - 2026-10-15

### Fixed

- The scene went below the fold on wide screens: the picture is now never taller than the screen leaves room for, so the title, the task, the whole picture with its label box and the side panel fit on one screen. Starting a mode scrolls the player to just under Moodle's top bar.
- The hazard numbers were not centred in their circles.

## [v1.0.2] - 2026-10-15

### Changed

- Release pipeline: no raw web service parameters are left. The scene editor's data and the JSON the player, results and paste preview receive are now PARAM_TEXT (every field was already cleaned as plain text).
- Multi-line function calls now put each argument on its own line (coding style only).

## [v1.0.1] - 2026-10-15

### Fixed

- Creating a picture seemed to hang, then "aireq_busy" appeared. A picture with hazard positions can take LMS Labs longer than the 100 seconds the site waited, so the answer was cut off and the request was left unresolved; asking again for that scene was then refused. The site now waits up to 170 seconds (and keeps the page running for as long), and the button counts the seconds while it waits.
- Asking again for a scene whose picture is unresolved now shows that request with "Check again" and "Dismiss" instead of an error. Nothing is sent again with a new key, so nothing can be charged twice.
- The scene card says when its picture is waiting, and "Create missing pictures" skips that scene.

## [v1.0.0] - 2026-10-15

First release, built on AI Soft Skills.

### Added

- Work task picker: industry, then sub-industry, then task (10 industries, 30 sub-industries, 120 tasks), with "Other" at each level and extra tasks from the site settings.
- Scenes with three hazards and up to two distractor hazard labels, played on the picture with a see-through label box (Hazard, Eliminate, Reduce the risk, PPE required), each row with an icon and hover help. Drag and drop, or tap to pick and tap to drop.
- Tagged 5 × 5 risk model: each control has a hierarchy level and lowers the likelihood and/or the consequence; the right elimination removes the hazard, and "cannot be eliminated because…" can be the right answer.
- Likelihood and consequence gauges, the risk matrix, risk rating badges and a "risk removed" bar.
- Study, Practice and Test modes, with grading, attempts, pass mark and completion rules.
- Hazard spots placed automatically from LMS Labs picture positions (when advertised), never moving a spot the teacher placed; guessed spots otherwise.
- Copy-the-prompt and paste-the-reply creation with a free preview, and LMS Labs scene drafts.
- Narrator voiceover for the situation, the hazards and the controls.
- Scene editor with collapsible hazard cards, control tags, reasons and the spot picture.
- Reports, backup and restore, privacy provider.
