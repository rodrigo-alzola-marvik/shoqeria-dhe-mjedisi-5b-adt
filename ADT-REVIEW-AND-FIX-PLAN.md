# ADT review and fix process

These are instructions for an AI agent. You will audit an Accessible Digital Textbook (ADT) against the printed book it came from, fix every problem you find, and report what you did. Nothing here depends on a particular book, language, model or tool: where a tool is needed, the instructions say what it must do, and you choose one you have.

## 1. Goal

Every screen of the final ADT must make sense, match the content of the book, and be usable. A learner opening any screen should understand at once what to do, be able to do it, and get feedback that is right.

- **The PDF is the source of truth for content:** what the text says, what each activity asks, which pictures belong where, and in what order.
- **The PDF is not the source of truth for mechanics or exact appearance.** A printed page says "circle" or "draw a line"; the screen must offer something the learner can actually operate. Judge each interaction on its own terms too.
- **Fix, do not just report.** A finding is closed only when it is fixed and re-checked, or when you have recorded why it could not or should not be fixed.

The result should be correct enough that a human only needs a quick consistency check, not a full audit.

## 2. Inputs

| Input | Required | Use |
| --- | --- | --- |
| Original PDF | yes | Source of truth for content |
| ADT bundle (all files) | yes | The thing you audit and fix |
| The bundle's own agent instructions (for example `AGENTS.md` or `CLAUDE.md`) | if present | The editing rules. They override this document wherever the two differ |
| Validation outputs from the tool that produced the ADT (accessibility assessment, visual review verdicts, a validation sheet, logged generation errors) | if present | Observations to triage in step 5. They may be separate files or inside a project database |
| Notes from earlier human review | if present | Extra observations, treated the same way |

If the PDF or the bundle is missing, stop and say so. Everything else is optional; record in the report which optional inputs you had.

## 3. Rules that hold throughout

1. **Read the bundle's own instructions first and obey them.** If the bundle declares an editing contract, every fix stays inside it. If the only way to fix something breaks the contract, do not apply it; report it as unfixed and say which rule blocks it.
2. **The delivered bundle must be correct as it stands.** Do not leave anything for the authoring tool to regenerate on re-import. Every file that holds a copy of, or data derived from, something you changed is updated in the same change:
   - an offline or preloaded copy that embeds pages, texts or indexes is rebuilt from the real files, keeping its code untouched;
   - interface and feedback strings stored as data (for example a translations file) are corrected there;
   - packaging manifests list the files that now exist.

   What stays off limits is compiled program code: the reader's scripts and generated stylesheets. If a fault can only be fixed there, report it. Where the bundle's own instructions forbid editing a derived data file that must change for the bundle to be correct, the correctness of the delivered bundle wins: make the change, keep it to data only, and list it in the report so the person re-importing knows.
3. **Keep identities stable.** Do not rename pages, section identifiers or element identifiers. New content gets new, book-wide unique identifiers. Keep every index file that lists pages, identifiers, texts or activities in step with the pages, in the same change.
4. **Do not change the book's content.** Do not add, drop, reword or reorder learning content beyond what a fix needs. Never invent text, answers or pictures that the PDF does not support.
5. **Do not act on assumptions about how the reader behaves.** Before changing an activity, read how the reader runtime handles that activity type and what markup it expects, or test it. Reading the runtime is allowed; editing it is not.
6. **Look before you judge.** A screen is reviewed by looking at its rendered screenshot, not only its HTML. Many defects (overlap, exposed answers, clipped pictures) are invisible in the source.
7. **Smallest change that meets the goal**, preferring something the reader already supports over anything custom.
8. **One fault, every occurrence.** When a defect comes from a repeated pattern, find every screen with that pattern and fix them all the same way.
9. **Never generate audio or timestamps.** Record which texts changed instead.
10. **Keep working files out of the bundle.** Screenshots, page renders, scripts, the findings register and the report live outside the bundle folder.
11. **Leave version control alone.** Do not commit, stage, branch, tag, stash, push, or contact any code-hosting service, even if the bundle sits in a repository. Leave every change as an ordinary uncommitted edit to the files, so the person can see exactly which files changed and decide what to keep. Reading the repository to compare files is fine. For your own record, keep an untouched copy of the bundle as received outside the bundle folder, and a running change log beside it.
12. **No silent gaps.** Anything you could not check, could not fix, or chose not to act on goes in the report with the reason.

## 4. Phase A: prepare

1. **Baseline.** Copy the bundle as received to a folder outside it (rule 11). This copy is what you compare against at the end.
2. **Learn the bundle.** Read its instructions, its manifest, the reading-order file, the table of contents, the text catalogue for each language, and at least one page of each kind (content, each activity type, quiz). Note the editing rules, the identifier conventions, the activity types in use, and the checklist the bundle says to run before hand-back.
3. **Learn the reader.** Find which activity types the runtime supports and what markup, attributes and answer-key format each expects. Note how it turns pages, loads text, and validates answers.
4. **Render the PDF.** Produce one image per PDF page and extract the text of each page.
5. **Serve the bundle** with a plain local web server and open it in a real browser engine you can drive (load a page, set the viewport, send keyboard events, read the console, take screenshots). Use a port nothing else is using, and disable caching: a stale cached copy showing old pages cost real time in earlier sessions.
6. **Find every derived copy.** Search the bundle for files that embed or repeat page content, texts, indexes or file lists (an offline preloader, a packaging manifest, a search index). For each, work out how it is built from the real files and write a small rebuild step you can rerun. Check before you start whether the copy already disagrees with the real files; if it does, that is a finding. While you test, make sure you are seeing the real files and not the copy; before you hand back, rebuild the copy and test once more with it in place.
7. **Screenshot every screen** at desktop width (1280 px) and phone width (390 px), full height, after the reader has finished loading. Record console errors and failed file loads per screen.
8. **Build the screen map.** One row per screen, in reading order: screen file, the PDF page(s) it comes from, its type, and one line saying what it asks the learner to do. This table drives everything after it.

If you cannot drive a browser at all, say so at the top of the report, do the checks that need only the files, and mark every visual and interaction check as not done. Do not claim a screen works without having run it.

## 5. Phase B: audit

Record every finding in a single findings register before fixing anything. Each entry has: an identifier, the screen, the PDF page, the category, a severity, what is wrong, the evidence (screenshot, element, measured value), and the proposed fix.

**Severity**

| Level | Meaning |
| --- | --- |
| Blocker | The learner cannot complete the screen, is told a right answer is wrong, or sees the answer handed to them; or content is missing or wrong |
| Major | The screen works but is confusing, hard to read, broken at phone width, or unusable by keyboard or screen reader |
| Minor | A blemish that does not get in the learner's way |

### B1. Structural checks (by script, whole book)

- The reading order, the manifest and the page files agree; every page exists and has the required root and section.
- No element identifier is duplicated or missing; every identifier in a page is listed where the bundle requires it; every listed text exists in the text catalogue and none is empty.
- Every picture referenced exists, loads, and sits in the folder the bundle requires.
- Activity classifications match the pages, with no duplicates or conflicts.
- No added stylesheets, external scripts or remote resources.
- Accessibility references (labels, described-by, labelled-by) point to real elements inside the same section. Check with an HTML parser, not text search.
- Any packaging manifest (for example SCORM) lists only files that exist and none that are missing.
- Run every item of the bundle's own hand-back checklist.

### B2. Automated accessibility and layout checks (every screen, both widths)

Use an accessibility rule engine if you have one, plus your own measurements:

- colour contrast of text against its background (4.5:1 for normal text, 3:1 for large text);
- content overflowing or clipped horizontally, and tables that lose columns at phone width;
- elements overlapping each other or text overlapping pictures;
- controls without an accessible name; pictures without a description;
- touch targets smaller than 44 px;
- heading structure: one main heading per screen, no skipped levels, not the book's running header;
- tables with data cells that have no header; invalid roles or attributes;
- activities with no way to submit or check, where the type needs one;
- script errors and files that fail to load.

### B3. Screen-by-screen review against the PDF

For every row of the screen map, put the PDF page image beside the two screenshots and answer each question. Do not sample; review every screen.

**Title**
- Does the screen open with a visible title, as its first content and its main heading?
- Is the wording the book's own? Use the heading printed on that PDF page (lesson, section or activity heading). A screen that continues a lesson or activity whose heading is on an earlier screen repeats that heading; it must not start with no title. Never invent a title: if the PDF gives none for that content (cover, a full-page picture), record the screen as an exception and say why.
- Is it styled like the textbook's headings: the colours, weight, banner or number badge the printed book uses for that level of heading, so the screen is recognisably a page of this book? The same level of heading looks the same on every screen. Reproduce the style with what the bundle's editing rules allow; legibility and contrast come before an exact match.

**Content**
- Is everything from the PDF region present: text, pictures, captions, every question and every item?
- Is anything there that the PDF does not have, or anything shown twice?
- Is the reading order the same as the book's?
- Is the text correct: no broken characters, question marks or boxes in place of letters, wrong diacritics, or print leftovers such as blank-box symbols, stray bullets, page numbers and running headers?

**Clarity**
- Would a learner know what to do here without the printed book? Is there one clear instruction?
- Does the instruction match what the screen lets them do? An instruction to circle, underline, draw, colour, cut or write in the book is a finding unless the screen offers that action or an equivalent one and says so.
- Is each answer field next to the prompt it answers, and is there exactly one per expected response?
- Are the fields visible as fields, and the right kind (one line for a word, several for a sentence)?

**Pictures**
- Does any picture show an answer? Look for answers printed inside the picture, labels that the printed page had covered or left blank, and filled-in examples that should be empty.
- Does the picture's description or caption give the answer away, repeat the caption, or describe the wrong thing?
- Does the picture carry text or labels that are also on the screen as real text, or that collide with fields placed over it?
- Is the picture complete, uncropped, the right one, and large enough to read at phone width?
- Is a picture missing that the activity depends on?

**Legibility**
- Is every piece of text readable: enough contrast, large enough, not over a busy background, not clipped?

### B4. Activity review (every activity, operated like a learner)

Run each activity in the browser using keyboard input only.

- **Can it be completed?** Reach every control, give an answer, submit.
- **Is the answer key right?** Work out the correct answers from the PDF and the content, then submit a wrong answer and a right one. A right answer must be accepted and a wrong one rejected.
- **Keys that can never be satisfied or make no sense:** an open question checked against one model sentence; every option marked correct; an empty key; a self-assessment or opinion question with a "correct" option.
- **Typed answers:** are reasonable variants accepted (capitals, extra spaces, letters with and without diacritics)?
- **Type fits the task:** does the declared activity type match what the learner actually does?
- **Stray items:** instructions turned into answer boxes, decorative pictures offered as answer cards, duplicated controls.
- **Feedback:** is it shown, announced to assistive technology, in the book's language, and true? Look for messages left in another language, raw placeholders, and claims that are false (for example "sent to your teacher").
- **Side effects:** do keys used inside the activity also turn the page or trigger something else?
- **Quizzes:** one correct option per question, the question is answerable from the lesson, and the explanation agrees with the key.

### B5. Whole-book checks

- **Repeated requests:** the same thing asked on more than one screen where the book asks it once (for example the learner's name).
- **Split and merged content:** one printed activity split so that a part no longer makes sense alone, or several tasks crammed on one screen when the reader can only check one activity at a time.
- **Consistency:** the same kind of screen looks and behaves the same way throughout: instruction wording, numbering, title and heading style (compare the titles of all screens side by side), colours, button labels.
- **Navigation:** the table of contents matches the book's structure and levels, every entry opens the right screen, contents pages are real links, and each quiz sits after the lesson it tests.
- **Language:** every interface string, label and feedback message is in the book's language.
- **Glossary and extras:** terms and simplified texts belong to this book and match its content.

### B6. Triage the validation observations

Go through every observation in the validation outputs and earlier review notes. For each one:

1. **Check it against the bundle as it is now.** Observations are often out of date: a reviewer may have proposed a correction that was or was not applied. Open the screen and look.
2. **Decide**, and record the decision and reason:

| Decision | When |
| --- | --- |
| Fix | It is real, it is present now, and it affects content, clarity, operability, legibility or accessibility. Add it to the findings register (merge with a finding you already have if it is the same fault) |
| Already resolved | The bundle no longer shows it |
| Not acted on | It only says the screen does not look like the printed page (banner shape, icon style, spacing) while the screen is clear and usable; or it is a false positive you have verified; or acting on it would break the editing rules or change the book's content |
| Cannot fix | It is real but can only be fixed in compiled program code, or needs something you do not have |

Rules of thumb: accessibility-engine violations are real unless you can show otherwise; "needs review" results must be looked at, not skipped; a rejection about fidelity of appearance alone is not a defect; a rejection that mentions clipping, overlap, missing or duplicated content, wrong reading order, or missing or misplaced answer fields is.

At the end of Phase B, write the findings register to a file. This is the audit, and it exists before any fix is made.

## 6. Phase C: fix

Work through the register: blockers first, then majors, then minors. Group findings that share a cause and fix the cause once.

### The fix loop (for each finding or group)

1. **Compare.** Look again at the PDF page and the current screen. Confirm the finding and its cause.
2. **Decide** the smallest fix that stays inside the editing rules.
3. **Change** the page, and in the same step every file that must agree with it (text catalogue, read-aloud wording, identifier lists, activity classification, reading order, table of contents), then rebuild every derived copy (Phase A, step 6).
4. **Check by script.** Rerun the structural checks (B1) for the files touched.
5. **Test in the browser.** Reload without cache. Rerun the checks from B2 to B4 that apply, at both widths. For an activity, submit a wrong and a right answer again.
6. **Look.** Take new screenshots and view them beside the PDF page. Confirm the finding is gone and nothing nearby broke.
7. **Record** the change in the change log and in the register: what was wrong, what you did, which files changed. Do not commit it.

If the check fails, diagnose before changing anything else, then go round again. After three failed attempts on one finding, restore the last good state, mark it "could not fix" with what you tried, and move on.

### How to fix the common cases

| Finding | Fix |
| --- | --- |
| Answer visible in a picture | Edit the picture so the answer area is blank, as on the printed page, and save it in the bundle's picture folder under the rules for replaced or new pictures. Check that the cover-up is clean and nothing else was lost. Update the description. If you cannot edit pictures, report it as a blocker left unfixed |
| Description or caption gives the answer away | Rewrite it to say what is visible, not what the answer is |
| Text baked into a picture collides with fields | Move the fields so they do not cover it, or use a clean picture and real text |
| Misplaced, missing or surplus answer field | Put exactly one field at each prompt, in reading order, with a label naming its question |
| Field invisible or wrong kind | Give it a visible border and the right control for the expected length |
| Instruction names a print-only action | Keep the learning goal; change the mechanic to an activity type the reader supports (grouping becomes sorting, joining with a line becomes matching, numbering becomes ordering, circling one becomes single choice, underlining several becomes multi-select, writing on lines becomes labelled fields) and reword the instruction to match. If the mechanic already works and only the wording is wrong, change only the wording |
| Open question checked against a model answer | Make it open-ended so any real answer is accepted |
| Wrong, empty or meaningless answer key | Rebuild it from the PDF and the content. Do not mark opinions wrong. Where you cannot be sure of the right answer, do not guess: flag it |
| Typed answer too strict | Add the reasonable accepted variants |
| Low contrast or illegible text | Change the text or background colour to reach the ratio, staying within the page's palette and applying the same change wherever that colour pair occurs |
| Overflow, clipping or overlap at phone width | Let the layout stack or wrap; a table that cannot fit becomes stacked rows that keep each header with its cells |
| Duplicated content or controls | Remove the copy that the content order does not call for |
| Repeated request across screens | Keep it where the book has it and remove or reword the other, without leaving a screen empty |
| Missing content | Restore it from the PDF, with new identifiers and text catalogue entries |
| Broken characters, print leftovers | Correct the text in the page and in the text catalogue; check the read-aloud wording too |
| Screen without a title, or a title that does not follow the book | Add the heading the PDF gives for that content (on a continuation screen, repeat the lesson or activity heading) as the first element and main heading, with a new identifier and text catalogue entry; style every title of the same level the same way, after the printed book's headings |
| Heading structure, missing names, invalid roles, table headers | Correct the markup; do not change what is shown |
| Feedback or interface text in the wrong language, missing or untrue | Correct or add the strings in the data file that holds them. If a string is hard-coded in compiled program code, report it |
| Navigation or contents wrong | Correct the table of contents and reading order together with the manifest |
| Several tasks on one screen that the reader cannot check together | Split into screens following the bundle's rules for adding pages, keeping them adjacent |

### Changes that need a human's eye

Apply these, and list each one in the report under "For human check":

- any change to an activity's mechanic or type;
- any new or changed answer key, and any key you were unsure of;
- any picture you edited;
- any content restored, removed or moved between screens;
- any text in the book's language that you wrote or reworded, if you are not a fluent reader of it.

## 7. Phase D: verify the whole book

After the last fix:

1. Rerun all of B1 and B2 on every screen, not only the changed ones.
2. Retake every screenshot and look at each changed screen once more beside its PDF page.
3. Rerun B4 on every activity you touched, and on a sample of those you did not, to catch side effects.
4. Rerun the whole-book checks in B5.
5. Run the bundle's hand-back checklist in full.
6. Rebuild every derived copy one last time, then test a sample of changed screens with the copies in place (nothing bypassed) to confirm the delivered bundle shows the fixes.
7. Compare the final bundle with the baseline copy and confirm every difference is explained by an entry in the register. An unexplained difference is either reverted or documented.
8. Confirm no working files, archives or reports were left inside the bundle.

Anything this pass finds goes back through the fix loop. You are done when the pass is clean or every remaining item is recorded as unfixed with a reason.

## 8. Outputs

### 1. The fixed ADT

The bundle, with all changes applied, correct as delivered: opened as it is, with no regeneration step, every screen shows the fixed content. It also stays valid for re-import under its own editing rules, apart from any derived data files listed in the report.

### 2. The report

One document, written for the person who will do the final check, delivered beside the bundle and not inside it. In this order:

1. **Summary.** Screens reviewed; findings by severity; how many fixed, not fixed and not acted on; which inputs you had; and the overall state in two or three sentences.
2. **For human check.** The short list from "Changes that need a human's eye", each with the screen and what to look at. This is the reader's to-do list, so keep it short and specific.
3. **Changes made.** One row per change, in reading order:

   | Screen | PDF page | Issue found | Fix applied | Severity | Source (own audit or which validation output) | Files changed |
   | --- | --- | --- | --- | --- | --- | --- |

4. **Issues found but not fixed.** Screen, issue, severity, why it could not be fixed (rule that blocks it, fault in compiled program code, missing capability, three failed attempts), and what would fix it.
5. **Validation observations not acted on.** Each observation, its source, the decision (already resolved, appearance only, false positive, out of bounds) and the reason. Group identical ones.
6. **Text that needs new audio.** Every text identifier that is new or whose wording changed.
7. **Not checked.** What this process did not or could not verify: accuracy of the book's language if you are not fluent, real screen readers, real learners, behaviour inside a learning platform, and any check skipped for lack of a tool.

Write plainly. Every row must be understandable without opening the register.

## 9. Done means

- Every screen has been reviewed against its PDF page at both widths.
- Every activity has been operated by keyboard with a wrong and a right answer.
- Every validation observation has a recorded decision.
- Every finding is fixed and re-verified, or listed as not fixed with a reason.
- Every screen has a visible title in the book's wording and heading style, or is listed as an exception with the reason.
- The whole-book verification pass is clean.
- The bundle passes its own hand-back checklist.
- Every derived copy matches the real files, and the bundle shows the fixes when opened as delivered.
- The report accounts for every difference between the baseline copy and the final bundle.
- Nothing was committed or pushed: all changes are uncommitted edits in the bundle folder.
