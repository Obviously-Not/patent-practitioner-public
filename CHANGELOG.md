# Changelog

All notable changes to continuation-drafter are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases
are the `v*` tags in the source repository.

This file is the **only** source of release notes: the release pipeline
deliberately does not generate them from commit history, because the source
repository is private and its commit subjects are not published.

## [Unreleased]

## [0.23.7] - 2026-12-27

### Changed

- **Add to Word says which switch to turn on when macOS blocks it.** A Mac asks for your permission before one program reaches
  another's files. Settings now names the place in System Settings to allow it, and then *Add to Word* works.

## [0.23.6] - 2026-12-27

### Changed

- **Keep typing in a new paragraph of a draft in Word.** After the panel saves a paragraph you added, the cursor stays in it, so the
  next words follow the last. Words typed while it is being saved join it too.
- **The Word panel says when a draft's paragraph is saved:** when you move to another one.

## [0.23.5] - 2026-12-27

### Added

- **Leave a finding of the reading before export as it is,** with a reason if you want one kept. It leaves the open points, and stays on
  the drafting step and in `readings.txt` with the date. A later reading that finds the same sentences keeps your decision, and
  *List it again* takes it back.
- **Two more forms of a multiple dependent claim are named with the paragraph of the MPEP that lists them:** a claim that chooses
  among claims not all before it, and one that names two sets of claims to choose from. Each counts as one claim for the fees.
- **Type the next claim or paragraph straight into Word.** A new numbered claim, a new paragraph of a draft and a new paragraph of
  a reply are saved in their place, with no button to press. A part pasted into another becomes that part's words.
- **The Word panel says what it needs.** It names the matter and what kind of document is open, says whether the last change is
  saved, and says why a locked line is locked. Words in the file that the program does not hold can be added, shown or taken out.
- **Answers in the Word panel list their sources** under the answer, with your question above it. An answer the program put
  together itself from a search says so.

### Changed

- **Claims download with one line for each element,** indented under the claim, and a draft's file is named in the panel by the
  draft's title.
- **Undo in Word is followed.** Taking back a change in Word, or one that came from the program, is saved like any other edit, and a
  paragraph that lost its number gets it back.
- **Two files open in Word share one connection.** A new code typed in one connects the other.
- **The line under an answer says who wrote it as soon as it arrives:** the model by name, or the program from what a step found.
- **Return saves the reason for a claim change,** and Command or Control with Return sends a question.
- **Deleting a matter for good deletes its papers first.** If this computer cannot delete one, the matter stays in the trash with the
  reason, so you can delete it again. Emptying the trash goes on to the other matters and says how many went.
- **A claim that names other claims' parts in its body,** as in "a system comprising the pumps of claims 1 and 2", is read as naming
  those parts and not as a choice among claims.
- **A digest you stop says when what it had read could not be kept,** so you know the next one reads it again.
- **Buttons repeated in a list on the Figures and drafting steps say which figure, statement or section they are for** to a screen
  reader.

## [0.23.4] - 2026-12-27

### Added

- **Continuation claims stay in step with Word.** Download the claims in Word, open the add-in, and a claim changed in either
  place reaches the other. *Add a claim after this one* is a button in the add-in's panel. Delete a claim in Word and the panel asks
  before it is removed from the program. No claim is renumbered for you. So far claims and drafts have been run in Word for Mac.
- **Patent drafts stay in step with Word,** provisional and nonprovisional. Download *Specification in Word* and edit the
  background, summary, detailed description or abstract by paragraph. Each sentence you leave alone keeps its sources, its
  check and your review mark; one you change becomes your own text. The draft's claims can be edited there too, and a
  nonprovisional asks why a claim changed before it saves it. Headings, the description of the drawings and review marks are
  locked, since the program writes them. While the program is drafting, the panel keeps what you type and sends it when it ends.
- **Edit one claim at a time on the Claims step.** Each claim has *Edit*, *Add a claim after this one*, *Move up*, *Move down*
  and *Remove* on its own card, so an edit here and an edit of another claim in Word both stand.
- **Take a sentence out of a draft.** *Take out* stands beside *Edit the text*, and the section as it stood is kept, to restore.

### Changed

- **Words the program does not accept stay in your Word file.** The panel says why, never writes over them or removes them,
  and sends them again when it can.
- **Paragraph numbers in *Specification in Word* are Word's own,** so they follow when you add a paragraph.
- **A code for Word also gives *Change matters*,** which saving claims and drafts from Word needs. If you connected Word before
  this release, make a new code in Settings, under Connections, to use it with claims and drafts. Replies keep working as they are.
- **A claim written with no space after a semicolon, or with two semicolons together, is kept exactly** in the Word download.

## [0.23.3] - 2026-12-26

### Added

- **Add to Word works on Windows too.** Press it in Settings, under Connections, and the add-in is in Word's list the next time Word
  opens, with no administrator. It needs Word of Microsoft 365, version 2302 or later, or Office 2024. So far the add-in has been run in Word for Mac;
  this is its first release for Word on Windows.
- **The description is read before export** for sentences that say the same thing twice, steps set in an order nothing in the
  description needs, and a figure called by two kinds of drawing. A model of another maker than the writer's reads it with the
  claims, says why for each finding, and each finding opens its sentence in your draft. The findings are in the open points and
  `readings.txt` too. A sentence standing twice in the same words is listed by the formatted copy's checks.
- **Each statement not in the filed provisional is read for a change of meaning:** a possibility made a requirement, an example
  made the rule, or a limit left out. The answer, with the source's words, stands beside the statement where inventors approve
  it, and in the open points, the readings and the working draft.
- **Each drawn figure gets a place in the detailed description.** When a proposed plan leaves a figure out, the checking model
  places it or says why no subsection describes it. You can choose or change a figure's subsection on the drafting step, and its
  introduction appears at once with nothing drafted again.
- **More drawing pages are shown and kept as filed.** The program draws notes and reference numerals added to a PDF as printed
  annotations, hatching and other pattern fills, shaded fills, and transparent and blended artwork. It reads JBIG2 scans, so
  their pages can be viewed, kept as filed and read by OCR. Pages set in Type 1 and Type 3 fonts, LaTeX papers among them, and
  in composite fonts that carry their own character map are drawn in the file's own letterforms. Anything on a page it cannot
  draw is still named.

### Changed

- **The assistant reads the examiner's reasoning.** For the Office action you are answering, it is given what the examiner
  wrote under each rejection's opening sentence, in the program and from Word, so an answer about a rejection rests on the
  reason given for it. A long section is shown to the first 3,000 characters and says that it was cut.
- **The check for an unanswered rejection counts a sentence about dependent claims for the claims it names.** "Claims 2, 4 and
  6 depend from claim 1" answers the rejection of those claims and leaves another rejection listed until you answer it.
- **The Word add-in is listed as Patent Tools,** a name Word's list has room for. The change arrives when the program next
  starts; restart Word to see it.
- **The add-in's panel keeps one connection to the program** however often you read the reply again, and connecting while the
  program is closed says to open it first.
- **Settings says what Word needs:** the program open before the add-in, and Start and stop runs to ask the assistant from Word.
- **A paper this computer cannot store is refused, and the matter stays as it was,** so you can add it again. When you remove a
  paper and a copy of its text cannot be deleted, every page says so until it is, and the program keeps trying, including each
  time it starts. A connection that could not be removed stays listed, so you can remove it again.
- **The formatted copy has an eighth check of form:** no sentence of the description stands in it twice in the same words.

## [0.23.2] - 2026-12-26

### Added

- **The matter's next steps stand under the assistant's newest answer.** Up to two, from the same list the page keeps, each a
  button that takes you to the place where it is done. Pressing one runs nothing.
- **Change that list by asking.** Tell the assistant to put a step first, leave one for later, add your own, or put its last
  recommendation on the list. It is done at once, the answer says what changed, and *Undo* puts it back. The list has the same
  controls beside it. A step the program counts leaves the list when its work is done, and one you set aside returns when
  what it counts has changed.
- **Ask the assistant what is left to do,** and it answers from that list.

### Changed

- **One list of next steps.** It is counted from the matter with no model call, it shows every step, and a continuation with
  nothing chosen to claim offers each way of finding it. The setting that let a model order suggestions is gone with the call.
- **Sending a message brings you to it,** wherever in the conversation you were reading.
- **The question before anything is sent names your model and your provider.** It reads "Send to OpenRouter?", or whichever
  provider you chose, says that the model runs there on your own key, and its button names the same place.
- **What a search or a digest would send reads at any width.** In the assistant, each label stands above its words, and a
  digest names the models you chose, each once.
- **A change that could not be saved on this computer is said at the top of every step,** with the reason and the matter it
  belongs to, until a save writes it. The program holds the change while it is open. A matter that could not be stored when
  it was made is stored by its next change.
- **The claim check reads every reference to a claim of the set, wherever it stands in the claim.** A reference followed by
  another patent or application is read as that document's.
- **More of the program's prompts leave the model free to say what it concludes:** the panel, the adversary and the comparison, the
  digest's statements and notes, the figure readings, the element guide, the ways around a claim, and the readings of a
  limitation and a ground. Scores carry the rubric version `judge-rubric@1.5.0`: compare drafts scored under the same version.
- **A claims support reading that does not finish keeps the earlier one,** and every other claim's.
- **A change to an inventor reaches their wording marks.** A corrected name is carried to the marks they approved. When an
  inventor is taken out, the marks stay as yours, their approval is cleared, and the question before it says how many.
- **Every date in the nonprovisional task is the USPTO's day,** read in Eastern Time wherever the computer is. A recorded day,
  such as the day a reading was made, is given in UTC and says so.
- **The filing papers follow the rules' own words.** The step shows seven checks of form, the title's 500 characters among them, the formatted copy sets its
  title and headings without bold, a claim numbered out of order is given with 37 CFR 1.75(f), and each declaration quotes
  35 U.S.C. 115(a) with its exception and says when a substitute statement is used. The entity answers are on the fee sheet.
- **The packet's readings file holds your decisions on the examiner lens,** each with its reason and date.
- **A Word file opens whatever was pasted into it.** Characters Word does not accept are left out wherever text is set.
- **A multiple dependent claim is counted for fees as the MPEP counts it,** in the reply, the file history's record and the
  application alike: as many claims as it refers to. A claim that names several others without setting them in the
  alternative is pointed out with its rule (37 CFR 1.75(c); MPEP 608.01(n)) and counted once.
- **"The preceding claim" stays the claim it was written after.** When another claim comes to stand before it, the download
  says so. A claim saved with those words before this version is saved once more first.
- **The claim set's check says when the draft it read has changed.**
- **A carried sentence you change so that it rests on another source is marked as an addition,** and an addition names the
  claims resting on it only while their readings are of the current words.
- **More of a PDF is read, and what is missing is said.** Both forms of LZW compression are read. A page whose content ends
  early is named where the file is loaded, and a filing form or proposed claims are asked for again from a complete file.
  Pictures in one ink or in a palette keep their tones, a picture missing rows is said, and a size no page could have is
  refused.
- **A kept drawing page's own sheet number is left out whether it prints dark or light,** or its record says it was kept.
- **Additions are approved as claims are,** with both buttons and the approving inventor.
- **What you type or choose in a row stays with that row** when the list changes, and each row's buttons say to a screen reader
  what they act on. The box for a provisional's pages takes a dash or "to", and names any part it cannot read.
- **A change that could not be saved is said, and leaves nothing half done.** An account kept again stays in its place.
- **Moving a matter to the trash stops its model runs,** so nothing more of it is sent to a provider.

## [0.23.1] - 2026-12-24

### Fixed

- **The claims in a reply show each change as soon as it is saved.** The claim listing and the claim set refresh when
  you save an edit, use a revision or undo one, and **Edit claim** opens with the claim as it now stands, so a second
  edit builds on the first. In 0.23.0, reload the page between two edits of the same claim.

## [0.23.0] - 2026-12-24

### Added

- **The assistant's claim tools work on an Office action matter.** They read the claims your reply proposes, or the
  claims in use while it proposes none. A revision is shown word by word under the answer; **Use**, or **Use this
  claim**, makes it the claims your reply proposes, every claim keeps its number, and **Undo** puts back what you had.
- **The assistant recommends a course when you ask which to take,** such as which filing to make, with its reasons from
  the matter. The answer names the model it came from.
- **A pre-filing audit for a continuation,** on the Reviews step and from the assistant: the drafted claims read for
  support, definiteness and the parent's claims, for what an examiner could raise, for numbering and dependencies, and
  against the figures.
- **A source in an answer opens the paper beside your work,** and a message left with no answer says why.
- **A review mark shows what changed since you marked it.** A mark on a drafted claim, a target, a reply's
  item, a provisional's section or statement, or the parent's facts keeps the work as you reviewed it, and once the
  work changes it shows the difference word by word, with **Mark it reviewed as it now stands**. A dependent claim's
  mark covers the claims it depends from, and a mark sent from a page showing older work is not taken. A statement
  a model rewrote after you reviewed it shows as reviewed earlier, with its earlier words.
- **A reply's argument shows how its claim changed.** Where the claim an argument was drafted against now reads
  otherwise, the argument shows that claim's difference since; where the claim is no longer in the claims, it says
  so.
- **A revision is kept on the matter.** The revised claims, their findings, and **Use**, **Use this claim** and
  **Undo** are the same in every open tab and after a reload, and a revision is not put over claims changed since it
  was made.
- **A revision you direct changes only the claims it returns.** Asked to change some claims, the revise pass
  returns only those, and every other claim stays exactly as it was; it can still remove and add claims.
- **The first run asks where models run.** Before anything else, the start screen asks whether models
  run on this computer, where nothing you draft leaves it, or with a provider's key, which works on
  any computer with nothing to install. Each answer states its facts, including the memory the model
  measured for this computer takes, and one is marked recommended for this computer. An
  organization's policy that keeps models on this computer answers the question for you.
- **Install Ollama from the program.** Choosing this computer offers **Install Ollama**: the program
  downloads Ollama's latest release from Ollama, checks it is signed by Ollama's publisher, and
  installs it (on a Mac, into Applications, then opens it; on Windows, by opening Ollama's own
  installer). The download shows its progress and time left, and Stop ends it. On a Mac older than
  Ollama supports, the card says so and points to a provider's key or a model server of your own.
- **A Windows installer.** `PatentPractitionerTools-Setup.exe` installs the program for your account
  with no administrator and no questions, adds a Start menu entry and a desktop shortcut, opens the
  program when it finishes, and is removed from Settings, Apps, keeping your matters and settings.
- **The Mac disk image shows what to do.** Its window shows the app, an arrow and Applications, with
  the words "Drag Patent Practitioner Tools to Applications".
- **Draft a nonprovisional application.** A fifth task, beside the provisional, takes a matter from a disclosure or
  from a filed provisional through claims, a full-length specification, figures, readings and the papers. It shares
  the provisional task's steps and adds its own:
  - **Inventors by name.** Each inventor's own account, their answers to the questions before filing, their approval
    of each claim version and which claims each contributed to are recorded under their name. A claim changed since
    an approval or a contribution was recorded is shown to be checked again.
  - **A reason with every claim change.** In this task a change to a claim is saved only with its reason.
  - **Readings by a model of another maker.** Each claim, with the claims it depends on, is read against the
    specification, each part shown with the sentence that describes it, and a quotation the program cannot find in
    that sentence shown as quotation not found rather than as described. Each claim term is shown with its basis, and the examiner lens reads the
    claims over the specification. Each reading is kept as a round, and a claim changed since is shown as stale.
  - **From a filed provisional.** Load it on the Papers step, then record its number, receipt date, cover date and
    inventors on the Nonprovisional step, which shows the 12-month date and the later dates under 35 U.S.C. 119(e)
    and 37 CFR 1.78, and the 12 months for a foreign filing under the Paris Convention, each with its rule. *Carry its text into the draft* puts the provisional's sentences into the detailed description in
    its own words, each citing its page, and marks every statement the provisional does not hold. Each claim is read
    against the provisional alone, wording the draft no longer says is listed for you to keep, restore or decide,
    and the question of incorporating the provisional by reference is asked before filing.
  - **The filing receipt read for you.** Load the provisional with its filing receipt (a Patent Center download or a
    scan) and its number, filing date and inventors are read from the receipt, each marked as read from it, with
    the receipt's date used over a date typed on the cover. Correct any value and yours is kept, the receipt's shown
    beside it; the papers' open points say which values came from the receipt.
  - **The formatted copy.** A DOCX of the kept draft with its claims, at 1.5 line spacing with numbered pages. It is
    made once no statement carries a review mark, and the step shows six checks of form, each with its rule.
  - **The papers and the packet.** The data sheet values with where each comes from and the missing ones marked, the
    fees at every entity size from the dated fee schedule, the entity questions with each answer, each inventor's
    declaration values, and a note of every open point. One archive holds them with the formatted copy, the drawing
    sheets and the readings, and lists each file with its checksum. The data sheet, each declaration and the fee
    transmittal are set out in Word to transfer to the USPTO's own forms; the program signs nothing and sends nothing to
    the USPTO. A nonprovisional matter's downloads are named for its task.
- **A filed provisional's electronic acknowledgement receipt is read** for its number, its receipt date and its
  first named inventor when no filing receipt is given; a filing receipt given beside it is read in its place.
- **Every inventor with no exact match is listed to confirm.** A provisional's inventor and a named inventor match when
  their names are the same words in the same order, and a receipt's "Family, Given" is read as the name it writes. Each
  name with no match is listed on its own side, on the step and in the packet's open points. The step also names each
  receipt's application number when two receipts differ, and states the notice due within 45 days of a foreign filing after a
  nonpublication request and the Government use licence rules for small and micro entity status.
- **The summary is drafted by claim group, with its benefits.** With claims kept, the summary states the problem,
  the core idea, one paragraph for each group of claims, and the benefits, each drafted in its own pass. In the
  draft's run, the writing model proposes the groups from the claims, and a proposed group that cites no claim is
  set aside and named. The summary's plan is kept beside the detailed description's, as versions you can change or
  restore, and lists any claim no group holds. The drafting step and a nonprovisional's open points list each
  benefit that cites no claim. A new nonprovisional starts with a standing paragraph for the end of its summary,
  which you can keep, change or drop.
- **The drafting step says when figures are drawn and the brief description of the drawings holds none of their
  lines,** and the packet's open points say so too.
- **A missing input or a step of another matter gets its own next step,** where it was offered the model steps.
- **A PDF that sets each word apart is read as paragraphs.** A line ends only where the page's baseline changes.
- **The provisional's claims step plans the claim set.** It counts total and independent claims against a plan, with
  the excess-claim fees a nonprovisional with these claims would pay, and a multiple dependent claim counted as the
  claims it refers to (37 CFR 1.75(c)). It also maps each earlier claim number to the current one, shows each claim's
  earlier versions, proposes a claim in the other claim types for you to take or leave, and finds ways around every
  independent claim in one job. Before you withdraw a claim from a drafted specification, a model of another maker
  reads whether the draft still describes it and lists the claim's terms the draft lacks.
- **The provisional's specification is planned and fuller.** Given no plan for a disclosure of several passages
  that names no mechanism, the draft proposes one, and falls back to the program's own plan when that fails; *Plan
  from the disclosure* asks for a proposed plan at any time. The draft adds a background in the client's words, a
  definitions section when claims are given, a summary that covers each independent claim, an introduction of each
  drawn figure where the part written around it begins, which follows the Figures step as the figures change, an
  example section and the standard passages adapted to the subject, each marked in the
  download. The checking model reads the title against the claims and says on the draft step when they differ, reads
  each benefit the summary states against the claims, and reads whether an adapted standard sentence leaves out its
  limit and whether a background sentence describes the subject itself.
- **Figures from the claims and the draft.** A model proposes a figure plan with numbered elements and briefs, the
  program checks it against the claims and the draft, a model of another maker reads each figure's structure and
  leaders, and your check of each figure is recorded with its open points. A figure the plan places in no part of the
  description is listed there too, beside the first sentence that uses its number, which can be the source's own figure.
- **A document cites by paragraph.** A disclosure document is cited by paragraph, and a PDF by page as well, so a citation opens at the paragraph and page it names. A matter saved before this has its
  citations matched to the paragraphs by their words the next time it is opened.
- **The checking model can run at a provider of its own.** Settings and `checking_provider` in the config name where
  the checking model runs, so a drafting model at one maker's own service can be checked by another maker's model elsewhere.
- **A run's record counts its remote calls and those that reported a cost.** A call whose provider reports none is
  recorded as unreported, never as free.
- **Get a file history from the USPTO on the Import screen.** Type an application, patent or publication number.
  The papers go to the matter that holds that application, or to a new reply matter; when several matters hold it,
  you choose which.
- **See the USPTO's list of papers before anything downloads.** Getting a file history lists the application's
  papers first, with the kinds the program reads ticked, and downloads only the papers you tick. The USPTO's own data
  on the application fills any caption fact no paper prints, marked as read from the USPTO; where a paper prints a
  different value, Matter facts shows both. The Papers step shows the application's status at the USPTO.
- **Correct a misread item by hand.** Each item of an Office action's reading offers **Correct this entry** for its
  claims, ground and references. A corrected item shows what the reading said, every step reads the corrected item,
  the work on it moves with it, and **Take back** restores the reading's entry. A correction is kept when the paper
  is read again.
- **Argue or amend, limitation by limitation.** In the side-by-side comparison of a rejection over prior art, each
  limitation can be marked **Argue** or **Amend**. The drafter follows the mark for that limitation and the item's
  response approach for the rest. A mark on a limitation the claims no longer hold is listed on the item with a
  **Remove** button, and is not sent.
- **A drafted claim amendment shows its claim as the claim listing will mark it**, with its status, before you add
  it.
- **Reply templates kept under names.** On the Papers step, a template can be kept under a name, used by any reply
  matter as its own copy, or removed. **Use this template for every new reply** keeps it under a name as the one new
  replies start with. A template kept by an earlier release is listed under its file's name and stays the one
  new replies start with.
- **Each matter keeps its own work as you move between matters.** A draft, an assistant's answer, a figure proposal or a
  save that finishes after you open another matter shows only on the matter it was for, where you find it when you go back.
  What you typed or opened on one matter is not carried to the next, and typing still being saved is saved before you go
  to the start page. A save refused after you left its matter shows your text to copy.
- **The program asks before typed text would be lost.** On the provisional and nonprovisional steps, text you typed and
  have not saved is named when you open another matter or reload the page, and you can stay and save it. When another tab
  saved a field you are typing in, you see both versions and choose which to keep. An account typed for an inventor stays
  with them when another is taken out or their name is corrected.
- **A form you are typing in keeps your text when the matter is read again.** This covers your writing standard, the claim
  budget, who contributed to each claim and a drafted statement being edited; a statement that changed meanwhile shows your
  text to copy. Who contributed to a claim, recorded in another tab first, is shown to you before yours replaces it.
- **Every claim number in a download is written from the claim it refers to,** wherever it stands in the claim's words, so
  the number follows as claims move. Where a number cannot be matched to a claim, the download says which claim and what to
  write; until then the claim opens and edits as before.
- **A claim's dependency is read one way everywhere,** when it is edited, numbered, opened, counted and charged for. Taking
  out the part that names another claim leaves an independent claim; a dependent claim's written opening names what its own
  parent is to; and levels of one claim that depend on different claims are numbered after all of them.
- **An edit of a claim whose numbers moved while it was open** is shown the claim as it reads now, with your words kept. A
  claim that names a withdrawn claim can be corrected by editing it.
- **A claim that names several others is read with all of them.** "Claim 1 or claim 2" and "claims 1 to 23 and 25" are read
  whole in the reply and the digest too. A review mark on such a claim may show as changed once.
- **A reading that needs a checking model says so at once** when none is set up, for support, withdrawal and placement, and
  the readings made before stay. A claim can then be withdrawn without that reading.
- **A reading that does not finish leaves the earlier one in place.** Claims read against the specification or a filed
  provisional, where its sentences go in the plan, removed wording, incorporation and the examiner lens each keep the last
  completed reading on the step and in the papers, with its date and model, and say why the latest did not finish.
- **A figure read again keeps what was read before.** When a figure's structure or its leads cannot be read this time, the
  earlier reading stays, with its date and model and why the latest was not made.
- **A figure check is of the sheet you viewed.** Your check is recorded with the version of each sheet you ticked. A sheet
  drawn again since is shown for you to view first.
- **Filing late, within the two months a petition allows, the fee sheet counts the petition's fee** (37 CFR 1.17(m)(3)), at
  every entity size and on the fee transmittal, with the dates it rests on.
- **December 24, 2026 is read as a day the USPTO is closed,** by its notice, so a due date on it moves to Monday,
  December 28.
- **A part of the disclosure keeps its reference numeral** when files are added or removed, and a saved plan keeps each
  subsection's own parts.
- **Drafting a section again and using the client's answers work from the current wording of each claim,** and a sentence
  changed from an answer stays under its own heading. Summary groups a draft proposes over saved ones are kept as the
  plan's next version, with the earlier ones there to restore.
- **Earlier drafts, a waiting revision and a waiting section redraft move to paragraph sources with the matter.**
- **A second provisional's sentences are placed again once the first is carried,** so its narrower sentences are always
  read against the first.
- **The step, the open points and the readings file say more of what was read:** the carried sentences changed in the
  draft now, each with the reading of its current words; what the examiner lens did not read, and why; each claim's terms
  and unread parts against the provisional; and each saved claim left out of the download.
- **A review that fails or is stopped leaves the last finished one in place,** with when and why the later one ended. An
  examiner lens that gets no answer from the model does the same. The Pre-filing audit marks a support line when its
  claim, a claim it depends on or the disclosure changes.
- **A provisional's drawing with typed labels or lines over a picture is redrawn from the whole page,** labels included.
- **Not in the provisional, marked everywhere the same way.** A statement is compared with every filed provisional the matter
  holds, in the step, the coverage list and every download. Text restored from a provisional you removed is marked and named
  in the open points.
- **The step says when the specification you downloaded has changed since,** its figures, claims and cross-reference
  included, whether you downloaded it alone, formatted for filing or in the packet.
- **A section drafted again keeps your edits in their own subsection,** and a revised draft shows the same figure lines,
  cross-reference and marks as the draft. A sentence written from the matter's record says where to change the fact.
- **The working draft, a waiting redraft and the assistant show the words of a claim a statement rests on,** and the working
  draft names the document it is for. A note on words quoted from a claim keeps naming that claim after you edit the draft.
- **The filing copy says exactly what is left to do before it is written,** and line breaks and tabs you type are kept in Word
  and PDF. Proposed figure lines are counted separately and pointed to the Figures step.
- **A client's short answer is read with the question it answers,** when it is checked, used to improve claims, or built on in a
  later round.
- **A page of a filed provisional's drawings that prints several figures is kept as each of them,** on one sheet of the set,
  with the page's own figure numbers read for you to check. A new figure takes a number that no figure, planned figure or
  filed provisional's text already uses.
- **Renaming a reference character also updates the figure plan and the briefs you have not drawn yet.** A new figure plan
  avoids the characters your figures use, a revision keeps the words it gives a planned box and lists each box that changed,
  and the filing papers' open points list figure numbers that repeat or skip.
- **A drawing page kept as filed keeps everything on it that is not white,** so pale lines, shading and photographs are carried
  whole up to the margins. A page that would be made smaller upright is set on its side when that keeps it larger, and its
  record says the size it was set at and what was left out. Figures kept before print as they did.
- **Drawing pages from a PDF are drawn as they print.** Line corners, clipped and masked pictures, inks and page units are
  followed, scans stored sideways are turned upright, and pages of many lines open in a fraction of a second. Text in PDFs
  that use the Mac's character encoding is read with its own dashes, quotation marks and degree signs.
- **Several disclosure files added together are each tried,** and each one not added is named with why.
- **Every open tab follows the others and every run.** With a matter open in several tabs of one browser, a save
  in one tab shows in the others within a second or two, as do the list of matters, the settings and a run's progress
  and end, whichever tab started it. A tab in the background catches up when you return to it. A field you are typing
  in keeps your typing; if another tab saved that field meanwhile, both versions are shown for you to choose. The
  matter's header says **Also open in another tab** while another tab shows the same matter. The tabs share one
  connection to the program, so many open tabs no longer hold back each other's requests.
- **A save from an older copy of a matter is refused rather than written over newer work.** When another tab saved a
  typed field after this tab read it (the reply, a claim, the matter's details, the provisional's settings, a
  target, a group's name or a paper's date), the save is refused and both versions are shown: keep yours, which saves
  it over the other, or take the other.
- **The Office action and your reply on one step.** A reply matter now runs Papers, Reply and Figures. The Reply step
  shows the Office action as its own text, page by page, each item marked on the examiner's sentence where it is
  stated, beside your reply, side by side where the step is wide enough and one at a time with a switch where it is
  not. A mark opens the item's card, which holds the item's work: its approach, the drafting, and its comparison
  with the references' pages. An item whose sentence is not found is listed above the text with the reason. A
  scanned action says its text is the program's reading, and each page opens the paper at that page. The claims as
  the action examined them and every paper of the record as read are each a fold below.
- **The remarks are edited where they stand.** Each paragraph is typed in place and saved by itself, with bold,
  italics, underlining, strikethrough, superscript and subscript, and the paragraph styles a reply uses, the marks
  Word shows. A paste keeps those marks and nothing else.
- **A Word add-in keeps an exported reply in step.** Pair it once with a code from Settings, which also adds it to
  Word on a Mac, and a paragraph changed in Word or in the program reaches the other. When both copies changed, the
  add-in shows both for you to choose. Word loads the add-in from the program on this computer.
- **More of a nonprovisional is yours to correct, and more of its dates are shown.** A claim's editor has a
  **Depends on** choice beside its words, and proposed changes taken one after another add up. An inventor's name can
  be corrected with everything recorded under it, or taken out. One file holding a filing receipt and the
  specification gives both. The dates say when one has passed, a filing date a scan left unreadable is asked for,
  and a recorded federal award adds the 10-month dates of the standard patent rights clause. The signing question
  covers an applicant domiciled outside the United States.

### Changed

- **The provisional's claims download follows the claims' own order**, each claim broad first and then its
  dependents, numbered from 1 with each dependent pointing at its parent's number. Replacing a claim version swaps
  it into the download in place, withdrawing one takes it out, and a fallback becomes a dependent claim on its claim.
  A withdrawn claim still in a saved download is listed as no longer current, with a control to take it out.
- **First claims and claim changes are drafted to stated properties**: each action with its actor, an operation or
  structure rather than a bare function, the source's own words, and an example kept as an example.
- **The examiner lens's 101, enablement and 102/103 statements are what your chosen model writes** from the readings
  above them, in at most three sentences, as its claim reading already is.
- **The digest shows every statement the checking model reads as faithful to its passage,** one that restates what a
  paper says about the law, a ruling or a reference included. A sentence is held for your release when it says a
  paper is silent on something, or when a summary sentence holds a number, a date or a claim number the sentences it
  cites may not hold. A digest saved by an earlier release shows these statements the next time it is opened.
- **A reply drafted from your template keeps your own opening, closing and conclusion sentences in your words.** A
  conclusion that names claims is still left for each matter's own claims.
- **The questions for the inventor go as the drafting model wrote them.** One that asks no question is sent in the
  program's own wording.
- **Export to Word carries every statement and passage the digest shows,** rows a digest saved by an earlier release
  included.

- **The Prosecution record says how many of the matter's papers no round holds**, counted by reason, and links to
  the Papers step, which lists each with its reason.
- **A paper left out of a download is named in its slot as not in hand, with the reason,** where it showed as
  checked off. When it is the Office action, the Office action step says so too.
- **A matter with a long file history opens faster.** On a 157-page history, the Office action step's record and the
  matter each load in a third of a second or less, where they took one to two seconds.
- **A drafted reply's opening and closing come from the layout the reply is framed in,** so a matter that chose a
  sample layout takes the sample's opening and closing.
- **A cite and the page view open a quotation at the same page**, the page of the program's own reading of the
  paper.
- **Figure briefs not yet drawn are kept in this browser for their matter**, with their parts and edits, so a reload
  or a closed tab no longer loses them.
- **A provisional's or nonprovisional's claim download follows the claims' order**, each dependent claim after its
  parent with its "of claim N". A fallback is kept as a dependent claim of the claim it falls back from.

### Fixed

- **Back from another site returns to the program signed in, in Safari too.** Safari had shown the sign-in page when
  you came back to the program with Back from a page of another site. Requests another site's page makes are still
  refused.
- **Two rejections of the same claims on the same ground each keep their own saved passages and review marks.** A
  passage saved to one is shown on that rejection and given to its drafter alone. A passage saved to such a pair
  before this release goes to the rejection that alone names its reference; one that either could hold is shown on
  both, marked as saved before the two were told apart, with a button to remove it, and is given to neither drafter
  until you save it again.
- **Taking back the acknowledgment that a provisional disclosure may be sent off this machine stops a run that is
  sending it.** No further call is sent, the run ends as Stop ends it, and the draft you had is kept as it was.
- **The Figures step and a reply item's saved passages each keep their own list of the specification's
  paragraphs**, so using one no longer empties or breaks the other until another matter is opened.
- **The continuation Draft step shows where each parent limitation entered the parent's record** again after a
  record is opened.
- **A figure brief not yet drawn survives a reload.** The Figures step keeps its briefs, with their parts, edits and
  confirmation, in this browser per matter until each is drawn.
- **The note that no model reads pictures waits for the model list**, so it no longer shows on the Provisional and
  Figures steps before the models have loaded. On a provisional matter with no specification, the Figures step now
  points to *Use the draft as this matter's specification*.
- **A passage id a model writes into claim wording is taken out** of a first claim, a part, a change and a covering
  or improvement wording, so it cannot reach the specification's claims. Claims saved before this keep their text.
- **An image the Office's text prints inside a claim is not read as one of the claim's words** in the digest.
- **A reply's excess-claim count reads a multiple dependent claim written as "claims 1, 2 or 4"** as the claims it
  refers to.
- **A drafted claim saved with its number prints the number once**, and a provisional draft saved before the summary
  gained its opening sentence exports again.

- **A reading stopped part way leaves no half-read paper.** The paper keeps the reading it had. A paper whose reading
  was stopped says so in plain words, and **Read it again** on the Papers step reads it in place, where adding it
  again left an unread copy beside the new one.
- **A draft stopped while its remarks are being checked is not kept.** It ends as any stopped draft does.
- **Getting a file history from the USPTO a second time finds the matter the first one made**, where it started an
  empty one.
- **Work on a paper always reaches that paper,** even when a fresh reading of the file history moves the papers
  between the page's load and your request.
- **A replaced claim version leaves the claim download**, in place of the version it replaced.
- **The Figures step on a provisional matter with no specification names the step that makes one,** and the hint
  that no model reads pictures waits until the list of models has loaded.
- **A digest saved by an earlier release keeps its level summaries when it is opened,** and the statements it shows
  are placed in each file's current text, as every shown statement is.

- **A reply template's title names the date of the action you are answering.** A template titled with the date of the
  action it answered no longer gives every later reply that date.
- **A reply template from another application adds only its form.** Its claim listing joins the matter's record only
  when the template is this application's own reply, or names no application.
- **Several tabs of the program can stay open.** A tab in the background no longer holds a connection open for its
  matter, so a sixth tab no longer leaves the others waiting on every request; shown again, it reads its matter anew.
- **A date in a file's name is shown as the file names it**, and the notes under a matter's dates show their dates in
  words, as the lines above them do.

## [0.22.0] - 2026-12-10

### Changed

- **Try the sample on an Office action opens application 18/023,186**, with its action and cited references side by
  side and a reply already drafted for each item. The double-patenting sample, 18/541,216, opens from its own button.
- **The side-by-side view marks where each limitation is discussed on a scanned action's pages within seconds.** The
  places are found together and each page's words are read once, so a 14-page scanned action is marked in about six
  seconds where it took close to a minute.
- **Drafting reads the reference an action means where its printed number fetches another inventor's publication.**
  Beside the note that says so, you can give the number of the reference the action means; the program fetches it
  by number and drafts from it for that citation, while the citation check still reads the printed number. Until
  you name one or record that you read both, drafting leaves the fetched publication's words out, so no drafted
  quotation is checked against another inventor's text.
- **What your chosen model writes is shown as it wrote it, everywhere.** A drafted reply's arguments, conclusions,
  citations and any reason it gives for an amendment are yours to keep, edit or cut. A sentence citing a case or a
  rule the program cannot check carries a flag saying so; nothing is removed for it. The program removes only a
  sentence copied from your own template.
- **Chat answers questions about the law.** Ask about a deadline, a rule, how an examiner could read a claim, or
  whether a claim meets a requirement, and the model you chose answers. An answer citing a statute, rule, case or
  MPEP section that this matter's papers do not hold carries a note naming the citation and saying the program did
  not check it.
- **The prosecution record keeps everything the reading model reports.** Rejections, reasons for allowance and
  statements in the papers are kept with whether their words were found in the paper, and a candidate's relation to
  the record is shown in the model's words.
- **The digest, the side-by-side view and the provisional task keep the model's statements.** A digest statement is
  held for your release only when it says a paper teaches or discloses something in a word its passage does not use,
  or proposes a silence. The provisional field guide, the field map and the questions for the inventor keep a model's
  wording unless it names a reference or asks who made something, and the reading list flags the language of merit,
  labels, score names, chatter and limiting statements.
- **An amendment's remark is read against the change it makes.** A model of another maker is shown the claim, the
  change and each claim the remark names, and a remark read as describing a different change is flagged beside it.
- **The drawn page of a scanned reference says it is being found.** In the side-by-side view, the evidence pane shows a
  placeholder and a line while the program reads a scanned reference page by page the first time it is opened.
- **A matter's steps say they are opening while its papers load**, rather than that the matter holds no Office action.
- **A claim printed in the same words in two claims papers is joined into one question across them.** When a group
  sits in a claim of a claims paper, the models that join questions and check them are told which other claims papers
  print that claim in the same words and which print it in other words, so the *By question* view can show one claim's
  passages from each claims paper together where the claim did not change. Where its words changed, the checking model
  joins them only when the question asks about words both versions recite. A canceled claim counts as no printing of
  the claim.
- **Each claim's versions are compared together when the join takes more than one call.** Every claims paper's
  group in one claim goes to the join in the same call, or in calls as large as fit when they do not fit one, so a
  claim's versions are read side by side before the rest are joined.
- **The join keeps going until every two groups were compared.** When a round of join calls joins nothing, the next
  round puts every two groups in a call together, each pair once, so groups that first sat in different calls still
  meet. A question the checks dissolve falls back to the smaller questions it was joined from, each checked on its
  own, and the models that join and check questions read what each group asks rather than how it is worded.
- **A question about a claim across actions and remarks knows which version of the claim each paper addressed.**
  When a passage of an Office action, the applicant's remarks or another paper concerns a claim, the models that join
  and check questions are told which claims paper first printed the claim as it stood on that paper's date, counting
  the claims it depends on, so passages about different versions of one claim are not read as one answer. Where the
  claims on that date cannot be read, nothing is named.
- **A claim whose own words stayed while a claim it depends on was amended is told apart from a claim amended
  itself.** Where claims papers print a claim, the models that join and check questions are told which papers print
  it in the same words, which print its own words alike and name the claims it depends on that read otherwise, and
  which print its own words otherwise, so a question about a dependent claim's own words is kept across an amendment
  to its parent.
- **A gap or repeat in the claim numbers is an objection to form under 37 CFR 1.126.** The examiner lens files it in
  its *other objections to form* column, and `critique` names the rule in the finding's label.
- **The examiner lens's run deadline is sized to its own calls.** `examiner-lens`, and a turn on a matter the lens
  can read, now give the run the time of every call the reading makes one after another at your provider's width,
  as a panel's deadline already counts its calls, so a long claim set read on your own machine is not stopped while
  each call is within its own deadline. `--timeout` and `CD_RUN_TIMEOUT_SECONDS` still set it when you give them.
- **Judge and best-practice keep each model answer when you ask.** `judge --raw-dir` and `bestpractice --raw-dir`
  keep every answer as the model wrote it in a folder of your own, readable only by you, as `critique` and
  `examiner-lens` already do. The judge's kept answer holds each criterion's score beside the final score it prints,
  and the best-practice review's shows every claim the model read.
- **The examiner lens's written-description reading asks a claim once more when its answer loops or does not parse**,
  sampling a little off its first answer, as the claim reading does, so a claim that reached its output limit
  repeating itself is read rather than left not read. A claim that fails on that second try, in either reading,
  says in its cell that it was asked again.
- **The examiner lens's 101 Step 1 asks what an examiner could read**, as every other step does: whether an examiner
  could read the claim as directed to a process, a machine, a manufacture or a composition of matter.
- **The startup banner says what the tool does with prior art.** It does not assess patentability, novelty or
  obviousness and does not search for prior art; given references, the examiner lens lists what an examiner could
  raise from them under 35 U.S.C. 102 and 103. The notice in `--json` output and exports says the same in short.
- **The examiner lens's claim reading describes what a claim's words say, refer to or leave out**, and where it
  names a requirement's conclusion it writes it as what an examiner could raise.

### Fixed

- **The keyboard hint on the Responses step reads cleanly.** A stray fragment of the page's code showed before it on
  every Office action with a drafted reply.

## [0.21.0] - 2026-12-08

### Changed

- **The digest groups each file's statements on their own, then joins groups of different files into one question.**
  A group now holds the statements of one paper, so a claims paper, an action and a reply are never mixed in a group
  by where they fell in a call; a paper too long for one grouping call is grouped in parts and its parts' groups
  joined. An examiner's passage is grouped knowing the ground or subject and the references of the item it sits in.
  Groups of different papers that the checking model reads as answering one question are then shown together under
  that question in *By question* and in the Word export, each group still named by its paper, and you can flag a
  joined question as you flag a group. A digest grouped before this shows its groups as stored, with a note.
- **Quit stops the program at once, whatever the page is waiting on.** A list of your local models, a file history
  from the USPTO, a search or a document being read now ends when you quit, so the program stops cleanly and an
  update installed from the interface starts its new version. A reference attached as a scanned PDF stops being
  read when you quit or close its page, and a reference read only in part is not kept.
- **On a Mac, the app's messages and questions open in front of your other windows.**
- **The digest's summaries by file always show something at the top.** Where the program's summary of a round or of
  the matter keeps no sentence, the page now shows the program's own account of that round or matter in its place,
  the lines it builds from the record's papers, rather than every line beneath it. The matter in brief is written
  with the matter's account beside the matter's summary, and where the matter keeps no summary of its own, the
  matter in brief shows the account's top lines: the rounds and actions, any allowance, the grounds of the latest
  rejection, and the claims papers read.
- **The examiner lens reads 112(a) written description claim by claim.** Each claim's parts are read against the
  whole specification with the program's claim support check: whether the specification describes each part, only
  names it, or never mentions it, and whether it describes the part's full breadth. A part read as not described,
  or as broader than what is described, is a finding on the claim's own words, with the paragraphs the reader
  cited and its question for the inventor.
- **A claim whose model spends its whole output limit thinking is read once more** at the next lower reasoning
  effort in the examiner lens's claim reading, and its row says so.
- **A claim whose reading repeats itself to the output limit is read once more** in the examiner lens, off greedy
  decoding, and its row says so if that reading fails too.
- **The examiner lens's written-description reading reads each claim's own limitations.** A claim's number, its
  status label, a dependent claim's reference to its parent and parts made only of joining words are left out, and
  a "wherein" clause is read as a part of its own, so a limitation that excludes something is read on its own.
- **The examiner lens's grid opens a cell on a click**, showing that cell's state, its reason and its findings, and
  a button shows every finding again. Each step of the 101 reading is shown by its name.
- **A claim set whose printed numbers skip or repeat is read claim by claim.** The examiner lens shows each claim's
  row under the number printed on it, and the critique shows the model each claim under its printed number and
  keeps each answer on the claim it names; an answer naming no claim in the set is held, not moved to another claim.

### Fixed

- **An examiner lens run cut short by its deadline exits with an error** (exit code 1) after printing what it read,
  so a script can tell a partial reading from a whole one.
- **A 102 and 103 cell is shown as not read when either of its two readings failed**, and its reason names which.
- **A finding the examiner lens cannot place under one of its columns is left out** rather than filed under 101.

## [0.20.0] - 2026-12-07

### Changed

- **The file history digest groups statements knowing each one's date, issuer and claim.** Grouping is shown which
  paper each passage comes from, that paper's date, whether the examiner, the Office or the applicant issued it,
  and which claim the passage is in, and is told that a question about one claim, or about one dated version of
  it, is a different question from the same question about another. Every statement on the page and in the Word
  export now names who issued its paper and which claim it is in, beside the file name. Groups remain a model's
  reading for you to check.
- **The examiner lens reads each claim together with every claim it depends from.** For 112(b), 112(d), 112(f) and
  form, each claim is read in its own call, shown after its whole chain of parent claims, against seven questions an
  examiner asks of such a chain: whether it narrows its parent or conflicts with it, whether it refers to something
  nothing in the chain provides, whether a step or element is left unused, whether a condition stays true after its
  step runs, whether a term's boundary is set, whether a generic word stands in for structure, and whether a reference
  could mean either of two things. The model thinks where it can (your reasoning effort if you set one, otherwise
  medium), so a run takes longer. A finding whose quoted words are not in the claim is held and says what was quoted;
  a claim whose reading failed is named in its row. The 112(a) written description column is not read by this
  reading, and its cells say so. Each finding remains one model's reading for you to check.
- **Closing the browser tab quits the program.** Once no tab shows the interface for 30 seconds, the program quits
  on its own, as **Quit the program** does; if a run, a reading or a download it started is still going, it quits
  once that is done and no tab has come back. A reload, or the interface opened again within that time, keeps it
  running, and it never quits on its own before a tab has opened it. **Quit the program** still quits at once.
  `CD_IDLE_QUIT_SECONDS` sets the wait.

### Fixed

- **Quit the program stops at once with a matter open or a run's progress showing.** It waited five seconds and then
  ended with the error "context deadline exceeded", which a program opened by a double-click on Windows showed in an
  error box. After an update installed from the interface, the same wait kept the new version from starting.

## [0.19.0] - 2026-12-04

### Added

- **A provisional can start with the claims.** The Provisional step has a **Claims** section before the draft. The
  program can propose up to three first claims from the disclosure, or you can paste your own; a claim is split into
  its parts. For each part the program can propose a change (keep it, use broader words with the disclosed example
  they cover, make it a fallback, or remove it), saying how the mechanism still works and asking the inventor where
  nothing supports the change, and a checking model of another maker than the claim's writer reads whether the
  disclosure describes each part, only names it, or does not mention it, and whether it shows the part's full breadth.
  Every claim version is kept; a change you take is a new version. You can add technical descriptions of your own,
  which the draft may cite for technical facts.
- **A draft uses the claims for wording and scope, never as proof.** Drafting approves and uses the current claim
  versions, and the button says how many. A sentence may use a claim's term with its disclosed example, and every
  technical fact still rests on the disclosure, the client's answers or your technical description: a sentence resting
  on claims alone is not kept, and the checking model is never given a claim as support. A broader term an approved
  claim gives passes only when its technical facts are read as supported, and is then marked as broader than the
  disclosure shows. Claims are kept apart from the draft, so changing one leaves a waiting revision usable, and text
  that used an older or withdrawn claim version is marked on the statement itself. A draft with no claims is drafted
  exactly as before.
- **Find ways around a claim.** For any claim in the Claims section, the program can propose realistic other ways to
  get the same result without one or more of its parts, each saying which parts it leaves out and how the other
  version works. Where one wording of a part could cover both ways, it offers that wording, which you can take as a
  new version of the claim; you can also start another claim from a way, describe it in your own words, or leave it
  out. Where the disclosure does not describe a way, the step says so and gives a question for the inventor about
  the system. Nothing here says anything about any product.
- **Keep improving the claims after a draft.** For any claim, the program can read the draft for details that could
  improve it: each shows what the draft says, the wording proposed, and the disclosure's passages that state it, or
  says that only the draft mentions it, which is not support. You can add a detail as a part, or replace the part it is
  for, as a new version. You can list the earlier work you have with your notes, and keep your own note comparing each
  claim with it; a claim with no note says it was not compared, which never means it is new.
- **A claim's gaps can go to the client.** Parts the checking model reads as only named or missing, or not supported
  at their full breadth, can be sent to the client's questions in the program's own wording, which asks how the part
  works or what other kinds it could take. The support of every claim can be checked again at once, as after the
  disclosure changes, and the check now reads the client's answers as well as the disclosure.
- **You choose which claims go in the provisional's download.** Each claim can be put in the specification's Claims
  section, numbered as you order them and set as your own text; none is included by default, and a part still needing
  support does not stop it. A claim's support read before the disclosure changed says so, and a sentence that uses a
  claim's wording keeps it as drafted. The options the program suggested with a draft are listed beside the claims.
- **Every question an answer round raises stays with the provisional draft.** Questions a round's proposed changes
  raise for you are listed under **For you to decide**, before and after you use the revised draft. Each says whether
  its change is in the revised draft or held, shows the two texts it is about, and stays open until you mark it dealt
  with. These questions never go in the client's file, and an open one does not stop you using a revision or
  exporting. New questions for the client that the revised draft raises are checked like the draft's own and join the
  client's questions when you use it. The revised draft also shows what each answer came to: the changes used, held
  or refused, and answers the model said need no change. If a round's time runs out after its revised draft is made,
  the revision is kept and the step says its question step did not finish.
- **A section drafted again keeps its missing-information questions.** When you keep a redrafted section, the questions
  its text asks about missing information join the client's questions, and restoring the earlier text takes them away
  again. A question you kept back stays kept back.

- **Draft again asks first, and the draft it replaces can be restored.** Before replacing a provisional draft, the step
  says that the new draft uses the current files and settings and that earlier answers and edits are not added. The
  draft it replaces is kept whole under **Earlier drafts**, with its edits, answers, section history, review marks and
  any revision waiting, and can be restored. A restore keeps the current disclosure, settings, plans, notes and
  permission to send, and uses the current client form. Answers typed for a draft that was replaced are kept on screen
  to copy and are never placed in another draft. If the program stops while replacing a draft, it finishes the change
  the next time it starts.

- **A section drafted again shows the edits it would replace.** While a redrafted section waits, the step lists your
  edits in the current text, which keeping the new text would replace. You can keep the new text with your edits added
  at its end, each marked to check its citations where it now stands.
- **The coverage panel lists the passages the draft does not cite.** Before a provisional download, the panel lists,
  closed at first, the disclosure's passages no statement cites and those cited only in a question or a suggestion,
  which the specification leaves out, each with its words and source. It says that it shows which passages are
  cited, not that every detail was used.
- **The examiner lens reads an application's claims statute by statute.** The new `examiner-lens` command, and the
  same reading offered in the conversation, shows a table with a row for each independent claim and a column for each
  statute: 101 subject matter, 102 and 103 against references you give, 112(a) written description and enablement,
  112(b), 112(d), 112(f), and other objections to form. Each cell says whether it was read, with findings, with none
  found, or held, and a finding on a dependent claim is shown in the row of its independent claim. A finding says what
  an examiner could write, with the claim's words and the passages it rests on; a 101 finding also lists the
  paragraphs a reply could answer from. The 102 and 103 reading runs only on references you give, and is not a
  search. Each finding is one model's reading for you to check, never a statement that a claim is or is not
  patentable.

### Changed

- **Client questions make sense without an attachment.** The question about a mechanism now asks, in the client's own
  words, how it works and which inputs, steps, outputs, conditions and failures matter, before they see any
  description of it. A question that rests on the program's general notes on the field with no topic it can name, or
  a missing-information question the program can only word generally, is kept from the client and listed for you
  under **For you to decide**, with the text it rests on.
- **Every model that reads a client's answer is shown the question it answers.** Drafting a section again, checking
  a statement, and the claims step's passes now see each answer with its question, in the program's words and apart
  from the answer, so a short answer reads in context; nothing rests on the question itself. Steps over a draft with no
  answers send exactly what they sent before.
- **The Claims section opens as one screen.** The claim and its parts are on the left, what was read and proposed for
  the part you choose is in the middle, and every claim's broad, middle and specific versions are on the right; on a
  narrow window they follow one another.
- **An answer opens with the question it answered, as it was asked.** The source view shows the question's exact
  wording from that round, even when a later round asks the same thing in other words. An answer saved before this
  release says its question's wording was not recorded.
- **The client's file reads the question lists again before every export,** so a question kept back, answered, or
  listed twice is never sent.
- **Critique and judge read an original application.** `--parent` is optional for both, since an original
  application has no parent claims, and `critique --raw-dir` keeps each model answer in a folder of your own, readable
  only by you.
- **The critique names the statute of each finding,** and also asks whether a claim's scope could be determined with
  reasonable certainty, whether a dependent claim limits its parent, and whether a claim states a function without
  the structure that performs it. A claim set whose printed numbers are not its positions, such as one family cut from
  a larger set, is read by its printed numbers.

### Fixed

- **A disclosure's downloaded ZIP is read after it is added.** Adding the ZIP under the export files was accepted, but
  the ZIP itself was kept in place of the disclosure.json inside it, so the Provisional step then said the file was not
  one complete JSON value and no draft could read it. The disclosure.json is now what is kept. A ZIP added before this
  fix stays unreadable: remove it and add it again.
- **A disclosure's code check is read for every section.** A disclosure exported with its check findings says, for
  each section drafted from cited code, whether a second model read it against that code and what it found. That was
  not read, so a section whose code was never read looked the same as one read and found to agree. Each section's
  finding now says which, the Provisional step names the sections whose code was not read or could not be told
  about, and a sentence the check quotes as contradicted is asked about even where the export lists it only there.
- **A question about a check's finding keeps its words.** A question that quotes a sentence of the draft and says
  what a check read in it (a second model did not pass it, a number in it was flagged, the code contradicts what it
  rests on, or it rests only on the program's reading) was rewritten as a general question about its subject, so the
  inventor was not told what was in doubt, and two such questions could be sent in the same words. These questions
  now keep their own wording, and a rewritten question worded the same as another question is not used.
- **A quotation that runs from a list's lead-in into its items is found** in the specification when a draft is
  scored, where the list's markers had kept it from matching.
- **The limitations audit reads every finding a model writes,** whichever form it takes, and drops an empty one.
- **No blank windows on Windows.** Opened from its shortcut, the program runs without a terminal window, and each
  program it ran for you (the OCR engine on every page it read, and the browser it opened) opened a blank terminal
  window of its own, one after another while a scanned file was read. Those programs now run with no window.
- **A drafted amendment names the claims it reaches only when it changes a claim.** An amendment whose words a claim
  already recites, or whose changed words the claim does not hold once, writes nothing into your proposed claims, yet
  it still listed the claims depending on that claim, as "Claims that depend on claim undefined take this change".
  It now lists them only when the amendment keeps its claim, and an amendment saved before this shows no such line.

## [0.18.0] - 2026-12-01

### Added

- **Provisional drafts handle time limits and stopped runs.** A run that reaches its time limit is marked incomplete and
  does not replace an existing draft. If there is no earlier draft, a partial draft may be saved if it has at least one
  drafted statement. It is marked as incomplete on the Provisional step, in Word and PDF downloads, and in the client
  questions, and it cannot be used as the matter's specification. Saved notices remain after a restart. Stopping a run
  before it starts saving keeps its new draft from being saved. If a save fails, the program tries to restore the earlier
  files and names any it cannot restore. Answers based on a draft that has since changed are not saved. Using a draft as
  the specification waits up to 10 seconds for its files to be free, and if the specification cannot be saved, the
  earlier one is kept.

- **A provisional draft can take its title from the disclosure.** A title you type is used first, then the title a
  disclosure export gives, then the matter's name. If exports give different titles, none of them is used and a draft
  waits until you type one or remove a file. The Provisional step, the working draft and the cover sheet of the Word
  and PDF downloads say where a draft's title came from, and for a title from the disclosure, who it says wrote it and
  that the program has no record that anyone reviewed it. The cover sheet can be removed, and nothing in the
  specification itself says this. Typing a title makes it yours, even when it is the same one. For a draft made before
  this, it says that the title's source was not recorded. The button that offered a concept's name as the title is gone.

- **A disclosure's ZIP is read as it was downloaded.** Add the ZIP, or the `disclosure.json` in it, under the export
  files. Two disclosures whose files have one name are kept apart, and a disclosure exported again under another name
  keeps the passages you chose and the plan's.

### Changed

- **Only what describes the idea is drafted from.** A disclosure export can say which of its fields describe the idea.
  The others, such as the agreement to the terms, who the idea was shared with and who helped, reach no drafting
  prompt. When a file does not say, only its text fields are used, and a notice says to read them. A matter drafted
  before this still opens; bringing it up to its disclosure marks the statements that cite a field now left out.
- **A provisional step goes on when its page is reloaded or closed.** Opening the matter again follows it, and Stop
  still ends it. A draft used to stop after two minutes with no page open, and nothing of it was kept.
- **Each step has one prominent action, in the program's teal.** The most likely next action of a step is filled in
  teal; a card's or a row's main action takes a pale teal tint; other actions are outlined in grey or are plain text.
  Hovering changes a button's fill and nothing moves.
- **The matter list is a light column beside the work,** with the selected matter in a pale tint, and the dark theme
  keeps it a step darker than the page. The note on estimated dates shows in the list only when the list shows a due
  date.
- **Text uses five sizes** (12, 14, 16, 20 and 24 px), so headings, text and labels are told apart at a glance.
- **An error appears under the button that caused it,** as a card with a red edge, and in the lower right corner when
  no button caused it.
- **Instructions you read once fold under "How this works".** Each step's keyboard keys are open the first time a step
  shows them and then as you last left them.
- **A provisional draft's section headings say where each section stands:** how many statements it holds, how many the
  checking model did not pass, and whether you marked it reviewed. A heading folds its section when you are done with it.
- **Every control in the side rail is at least 24 px tall.**
- **An outlined button's label is in the program's teal,** so it reads lighter than a tinted main action. The start page
  offers its two extra reply samples as plain links.
- **The list before a download reads as a table:** each claim, item or section on one row, with the download and Back at
  the top of a long list as well as the foot.
- **A digest's statements are separated by a rule,** and a chosen passage's heading reads as a heading.
- **A quotation found word for word on the action's page reads as text with a check mark before it,** where a whole
  green paragraph made it hard to read. A guidance's date is printed once.
- **Counts read correctly:** a matter with one turn says "1 turn", and a single fact added from the claims says "It can be
  taken out again".
- **Usage reports name provisional drafting.** Drafting a provisional, placing the client's answers in it and drafting
  one of its sections again are now reported as `provisional`. They were reported as `other`. What else is reported
  does not change.

### Fixed

- **Changing the provider during a run no longer sends its text elsewhere.** Whether a run's text may leave this
  computer was decided from its models' names, and some models were connected later, by what their names meant then. A
  model name with a slash can mean a local model under one provider and a remote one under another. So a provider
  changed in Settings during a provisional matter's draft could send the drafted claims to a remote reviewer without
  the matter's acknowledgment. A long digest could send its last steps text from a file kept on this computer only.
  Each connection is now checked by the address it was made to call, and a checking model by where the text was really
  made. A review that is refused says so and the draft stands. A refused digest step stops and says why.
- **Claims and readings keep where they were made.** Reading drafted claims against the parent's, and reading which
  items an action withdraws, could send a remote checking model text that was made on this computer. The comparison
  also never asked a provisional matter's acknowledgment. The program now keeps which claims, word for word, were made
  off this computer, and where each action was read. A remote checking model is sent only those. Anything else counts
  as made here, including claims you edit and everything saved by an earlier version. It still opens, and a checking
  model on this computer can still check it.
- **A disclosure keeps its protection.** A digest with a remote step now needs a provisional matter's acknowledgment as
  well as the digest's own yes. A matter that has been worked on as a provisional keeps needing it after its task is
  changed or its files are removed. A chat turn asks again before its answer. A draft or revision whose matter is
  deleted before it begins stops. When a matter cannot be opened, the page no longer keeps the previous one's text.
- **A passage you marked reviewed on an Office action stays on its rejection.** The mark is kept by the rejection
  itself, so a newer paper, or a re-read that orders the rejections differently, no longer moves it onto another
  rejection, and a re-read that rewords the rejection carries it along.
- **A plan of the detailed description keeps the words of each passage it rests on.** When a document is replaced
  and a passage moves within it, the plan follows the passage; when the passage is now worded otherwise, the plan
  says so and the draft waits for you to choose its passages again, rather than drafting from other words.
- **A provisional run goes where the model picker shows.** Each draft, answer round and section redraft carries the
  provider you chose, so a model chosen at OpenRouter is no longer sent to this computer's Ollama. A model name sent
  to Ollama, which does not list it, is refused with that reason.
- **A revision that deletes the words a critique found unsupported is kept,** however much shorter it makes the
  claim. A shorter revision that drops any other words is still refused.
- **The client's answers reach the draft with their questions,** so a short answer such as "no" or a value is read
  against what was asked. The question is never cited as the client's words.
- **An export is never read as the client's words.** A damaged, wrapped, joined or renamed export added as a document
  could be, and the advice for a damaged one was to add it that way. It is now found by its contents, whatever the
  file is named. A damaged JSON file is refused, and the message says to export it again. One saved with a byte order
  mark is read.
- **A question to the client says only what was read.** When no checking model had read whether a sentence used a
  number that a check flagged, the question said that the draft stated it. It now says which part of the disclosure the
  sentence cites, what was flagged there, and that this was not read. The same goes for a sentence the code
  contradicts.
- **The conversation is told when the draft open beside it is incomplete.**

### Also in 0.17.0

These shipped in 0.17.0 and were missing from its notes.

- **An Office action read side by side with its sources.** Each item of the action opens in three panes: the claim's
  limitations, the examiner's words on the action's page, and the cited evidence highlighted on its page. An items
  navigator, a claim selector and keys (J and K) move through them, and the view is kept in the address.
- **The examiner's discussion of each limitation is read by a model** and checked by a second model of another maker,
  and the citation tables are built from that reading. A drafted amendment replaces the words it changes inside the
  claim.
- **A citation audit.** When the number an action prints fetches a different publication from the one its passages
  match, the item says so, and keeps your note that you have read both.
- **A section 101 view:** the examiner's basis, the dated guidance and the specification's paragraphs, side by side.
- **Drafted arguments and amendments name the limitation they speak to,** with their evidence a click away. A model of
  another maker reads every drafted point for a verdict, a forecast or a reason given for an amendment, and holds any
  such sentence back.
- **The Office Action Summary form's boxes are read from the page** by a vision model and checked by another maker.
- **Each unit of a reply says where its words came from,** the reply has a formal preview, and passages found by a
  search can be saved for drafting.
- **Papers:** the file history can be fetched by patent or publication number; any kept paper opens inside the
  program, beside the work, and two can be open side by side; a paper takes your notes; every kept paper can be
  copied out as one zip; proposed claims can be read from a Word file; a reading's cited references are fetched when
  it is stored.
- **The reply:** a notice of allowance can be answered by an amendment under 37 CFR 1.312; every caption fact shows
  where it was read and can be corrected; drafting instructions are kept for every matter; canceled claims are listed
  on one range line, with a status sentence opening the remarks; your name, registration number and telephone are
  kept once and filled in; the matter list names each matter's application number; a matter whose own application is
  allowed or issued says so.
- **Provisional specifications:** the disclosure is read by kind; the client's questions are sent or kept back one by
  one; one section can be drafted again; the detailed description is drafted from a plan; pictures are read into the
  disclosure; figure lines are proposed; your standard paragraphs are used.
- **Claims and figures:** a claim is cut one way, with its lead-ins as limitations of their own; the claim listing
  marks each claim's dependency; figure lines are shorter; a photo taken on a phone is read the right way up.

## [0.17.0] - 2026-12-01

### Added

- **Passages you choose for the summary, the abstract and the field.** Beside each of those sections you can choose
  passages of the disclosure; the next draft of the section is shown them as your picks, and still cites each only
  for what it says. A choice whose passage the disclosure now words otherwise is marked and not sent.

- **The provisional downloads show their coverage first.** *Working draft in Word*, *Specification in Word* and *PDF*
  open a panel of each section's review mark, open notes, statements still marked, citing no passage or citing a
  changed one, and the disclosure's passages no statement cites, before the file is saved.

- **Each claim's limitations beside the parent's specification.** Under each drafted claim, its limitations, each with
  the paragraph of the specification a model read as describing it, shown once a checking model of another maker
  reads it the same way, and saying who read it. *Open beside the specification* steps through a claim's limitations
  with that paragraph (at its page when the specification is a PDF) and the drawing sheets its reference characters
  are on; the claim and the limitation stay in the address, so a reload or a link reopens them.

- **A list before every download.** Before the claims are saved as Text, Word or PDF, as before the reply's Word file,
  a list of what the matter keeps about each claim: your review mark, the passages saved to it and your notes, the
  critique's findings, words its text holds that the specification's does not, limitations with no passage shown,
  and the embodiment the claims were drafted toward. It lists; the file is the same whatever it shows.

- **The parent, said as a fact.** The Claims step says whether the specification is the parent's application as filed,
  read from its file history, or compares one given separately with that paper paragraph by paragraph, and states the
  parent's number, filing date and the benefit it claims. You mark the facts read; the mark says when they change.

- **The conversation is shown the part of your work you have open.** A message asked with a provisional section or
  subsection open is answered with that part's statements and the passages each cites in front of the model, and a
  quotation of one of those passages is found where it was quoted from; a message asked with an Office action's item
  open names that item for any action of the matter, not only the latest. The conversation now also records when a
  message was asked on the Provisional, Figures or Claims step.

- **A provisional statement's passage opens at its source.** *Open beside the disclosure* on a section, or *Open at its
  source* beside a passage a statement cites, opens three panes: the section's statements, the statement chosen with
  the passages it cites, and the passage chosen where it came from: among its document's other passages, the cited one marked; a picture with the
  words read from it and its description; an answer with its question; or, for code a scan read, the file and lines it
  was read from and the scan's cited lines around it, the region holding the excerpt marked, each region labelled as
  code or as the scanner's text. When the disclosure has changed since the draft, it says whether the passage now
  reads otherwise or is no longer there.

- **Continuation claims and embodiments, and provisional sections, take your marks too.** Each drafted claim and
  each embodiment can be marked reviewed, and says when it has changed since; each embodiment and each section or
  subsection of a provisional takes your notes, which stay when the specification is replaced. A paragraph of the
  parent's specification can be saved to an embodiment, which drafting toward it is shown, or to a claim, which a
  revision is shown, each as your pick. A provisional plan's subsection can be given or relieved of a passage.

- **A paragraph is chosen from a list.** Saving a paragraph of the specification for drafting lists the
  specification's paragraphs, numbered or not, in place of a number to type.

- **Any evidence can be saved for drafting.** Beside a passage the examiner cited, "Save for drafting" keeps it for
  that limitation, and an item can keep a paragraph of the specification by its number, for the ground as a whole,
  so a § 101 item takes one too. The drafter is shown each as your pick, labelled by where it came from, and the
  item lists what is saved.

- **You can mark an item of the action reviewed.** The mark is yours: it stays until you clear it, and the item says
  when its draft has changed since you marked it. The Responses step, the Reply step's grounds and the step's summary
  line show it.

- **Notes on an item.** Each item of the action takes your own notes, kept with the item and, like every note,
  never written into an export or sent to a model.

- **The Word file is preceded by what the matter keeps about each item.** "Reply in Word" first lists each item with
  its approach, what waits for you, your review mark, saved passages, open notes, whether the reply mentions it, and
  any citation whose printed number fetched another inventor's publication. It lists and never blocks the download.

- **A citation note is answered where it is shown.** "I have read both" now sits beside the note that a reference's
  printed number fetched another inventor's publication, whether or not a model has read the citation.

- **The action's page chooses a limitation.** In the side-by-side view, where another limitation's discussion
  stands on the page shown is a button that selects that limitation.

- **The Responses step keeps its place on a reload.** The open item, its side-by-side view and the limitation shown
  are kept in the address, as the Office action step's are.

- **Adding a drafted amendment to a claim you have edited asks first.** The reply shows your wording beside the
  proposal and offers to replace it with the proposal, to make the change in your wording where it still fits, or
  to keep your wording. A claim you have not edited is added as before.

- **The Reply step lays out the action ground by ground.** One card per ground, in the action's order, with its
  claims and references, and either a model's description of it (naming the model that wrote it and the model of
  another maker that checked it) or the examiner's own words with a button to describe it. The cards describe the
  action; they do not say whether a ground is right.

- **A revision of drafted claims can be taken one claim at a time.** Each changed claim has its own "Use this
  claim", Undo puts the set back, and a claim taken is kept with the matter. When a revision holds a different
  number of claims than the set it came from, it is offered whole, and the step says why.

- **The reply's Word file numbers the pages its introduction refers to.** "Begins on page" is a page field to the
  section's start: LibreOffice fills it in when the file opens, and Word when the fields are updated, which printing
  does. Until then it reads "[page]".

- **A provisional matter shows what a draft will read before you draft.** Beside the disclosure, the step lists each
  mechanism by its reference numeral with its concepts and components, each scanner export's schema version, the
  passages by source, any concept a loaded export depends on and no loaded export holds, and the fields not drafted
  from.

- **A digest shows the program's summaries where you read it by file.** At the top, the matter in brief and the
  matter's summary, then each round's under its heading; each file's summary under its line, and each part's under
  its own. Every sentence is written from the level beneath it and read by a second model; what the checks set aside
  is counted, not shown. A sentence held for you to release (a value, a ruling, a silence) shows its words beside a
  button that releases it, and a release can be taken back.

- **Draft a provisional specification from an engineering disclosure,** a fourth task on the first screen,
  for computer-implemented inventions. Load a code scanner's concept export files and the client's documents,
  each document marked as the client's own account or as text a model wrote, give the technical field,
  and draft. Every statement shows the passages it rests on and what a checking model of another family
  read it as; questions for the client come with the draft, and their answers are placed in a revised
  draft you use or leave. A field you or your client corrected in the scanner is read as a person's own
  account, not as the scanner's description. Beside the draft, a reading list and a field map of what a model recalls the
  field commonly does, labelled as recall and not a search, which never enter the draft. The draft can
  become the matter's specification, which the Figures step then reads, and downloads as Word or PDF
  with the notice on a cover sheet you remove; the step says when the draft has changed since that download.
  A statement the checking model did not pass, or one resting only on a model's description, carries a review
  mark in the specification's own body until you mark it reviewed on the step, and the step counts them. The
  working draft, with every passage and reading beside each statement, downloads as Word. The clean specification can
  follow your own form: load a specification of yours, say which section each of its headings is, and its sections
  come in your order under your headings. The drafting is Beta and has not been measured against
  filed specifications yet: read every statement against the disclosure. The disclosure stays on this
  machine with the matter, and a model off this machine is used only once you acknowledge, for that
  matter, that its disclosure may be sent.

- **The digest states a ruling a paper makes, attributed to that paper and checked like every other
  statement,** in the program and in the exported document. Where a passage reported a ruling (a claim
  allowable if rewritten, a ground of rejection), the digest showed only the passage's words and left it
  out of the export; it now writes the sentence, naming the paper it comes from, and the checking model
  reads it against the passage like any statement. A sentence that states a ruling or a reading of a
  reference no passage states is shown as the passage's own words. A digest made before this keeps such
  passages as it showed them until it is run again.

- **The digest holds a restated ruling, a stated silence and a summary's value for you to release,**
  until the checking model's reading of that kind of statement has been measured. A sentence the checking
  model passed that restates a ruling or a reading of a reference, or says a document is silent on
  something, is shown as its passage's own words, with the program's sentence beside "Release the program's
  sentence" so you read what you would release, and is left out of the exported document; once you release
  it, the sentence is shown and exported, and it is held again if a later check changes it or you take the
  release back. A summary holding a number, date or claim number is held the
  same way, with what it rests on shown in its place. A digest made before this is held the same way
  when it is next opened.

- **The digest's checking model now also decides whether a sentence states a silence, a hedge or a
  teaching its passage does not.** A sentence saying a document is silent on something, one that makes
  optional or conditional what its passage states outright, and one saying a reference teaches or
  discloses what its passage words differently, are written and checked against the passage like every
  statement; one the checking model reads as saying more or less than the passage is shown as the
  passage's own words. A digest made before this keeps what it withheld until it is run again.

- **The digest writes and checks statements from a paper in any language the models read.** A file
  that is not in English is digested like any other, each statement checked against its passage by the
  checking model, which refuses what it cannot read; the file's line in the digest no longer says it was
  not read as English. A digest made before this keeps such a file's passages as it showed them until
  it is run again.

- **The model that chooses how to answer a message now also reads what it names,** the Office action, the
  statutes of its rejections, the kinds of item, the references and the paper, in whatever words the message
  uses, and the digest's view. The examiner's citations, the reply drafted and checked, and the papers put first
  follow that reading, so "the anticipation rejection" or "the restriction" is read for what it asks; dates,
  claim numbers and patent numbers are read as printed. A message whose reading names nothing leaves everything
  open, as before.

- **The checking model now reads whose words each passage under a digest summary holds,** the paper's own or
  words it quotes from someone else, so a summary joins only what one source says, whatever quotation marks a
  passage carries. A passage it has not read stands on its own in the summaries. A digest's summaries made
  before this are written again with the next digest.

- **The checking model now decides each digest group's question,** reading whether it asks something each
  member's passage answers and whether it says anything none of them says, so a question written in other words
  than the passages' is read for what it asks. A group that loses a passage that does not answer its question
  has its question read again against the passages that remain. The question is checked by a model of another
  family than the one that wrote it: with a grouping model of the checking model's family chosen in Settings,
  each question is shown unchecked and marked so.
  A question the checking model passed says that how well that model reads a group's question has not been
  measured yet, and the digest counts, in one note, the statements it passed whose reading of a hedge added or
  dropped has not been measured either, so you know which readings to weigh. A digest made before this shows both
  too.

- **The checking model now reads the claim a digest statement names** ("regarding claim 7", "in claim 3") as
  part of the sentence, beside the words of the paper the claim was taken from. A sentence whose passage it
  reads as right and whose claim it reads as wrong is shown without naming a claim, and the digest says how
  many were. In a digest made before this, a statement naming a claim says the claim has not been read, and
  so does one whose claim a later check placed again, until the digest is run again.

- **Beside each digest statement, the notes are now facts about its passage:** that the same words appear in
  another file, and that the passage is in text whose visibility on its page could not be checked. Whether a
  sentence says more, less or other than its passage is the checking model's reading, which decides whether the
  sentence is shown. A digest made before this shows the same two notes and no others.

- **The checking model now decides whether a summary's numbers, dates and claim numbers stand in what
  it summarises,** so a value its source writes another way (a range of claims in words, a date in
  another form) is read for what it says. A summary is shown only when the checking model's reading of
  it accounts for every word of it, each part resting on what it cites.

- **Copy for Word copies your reply's text with its paragraphs intact,** beside Reply in Word on the
  reply to each action. Word pastes each paragraph as its own, with each section heading of the
  action's items in bold, the same paragraphs the Word export's remarks carry; anywhere else it pastes
  as plain text with a blank line between paragraphs. It copies the reply as you last typed it, and
  leaves the caption, conclusion and signature block to the Word export.

- **Rename a part's number or name beside the drawing, and every figure follows,** lettered words
  included. The specification is not changed: each place it names the part is listed with the change
  marked, checked where the number says which part is meant, for you to reword, apply or leave. A reply
  exports applied changes as amendments to the specification; a figures or continuation matter downloads
  the changed specification with a list of what changed, and a figures matter the amendment form too.
  35 U.S.C. 132(a) is quoted beside them.

- **Every run shows how long it has been going and, once one like it has finished on this computer,
  about how long is left.** A line at the top of every screen lists each run in progress. The time
  left is given as the range runs like it took on this computer, and reading a matter's papers,
  checking statements, drafting a reply's items and reading drawing papers narrow it to one time as
  their steps finish. A run on a model that has to load first counts the loading in. The figure
  estimate reads every figure drawn on this computer with that model, from any matter.

- **Every run that calls a model has a Stop beside its time,** in the line at the top of every screen,
  and a stopped run says it was stopped, on every screen and in every tab following it. A stopped
  figure keeps its reading of the specification once that reading is finished, and drawing it again
  with the same model starts from it, with Read it again beside Draw to start over. A local model stays
  loaded after a Stop, so the next run starts at once.
- **The matter list shows each reply's estimated first due date** under its matter, with the same
  words, mailing-date note and warning as the matter's own header, and names the matters whose date
  falls in the next 30 days. The window is a setting under Settings, The matter list. A matter whose
  record holds a reply after its Office action shows no date.

- **The matter list can be ordered by client or by estimated due date,** soonest first, and filtered
  by a matter's name or client. Press `/` to reach the filter and Escape to clear it.

- **The theme is System, Light or Dark** in the menu. System follows the computer's own setting,
  including after Light or Dark has been chosen.

- **A tab left in the background shows a drafting run's progress in its title,** in the program's own
  words, then Finished or Stopped.

- **Group shapes, name new parts and letter words in the drawing editor.** Select several shapes with
  Shift-click or by dragging across the sheet, then make them one part or group their parts under one
  reference character, which is lettered with a freestanding arrow toward them. Add, move, reword or
  delete a word on the drawing; the program letters it at the sheet's lettering size. Each change is kept
  with the drawing as one version, which one Undo returns.

- **A figure can start from another figure's drawing.** On the New figure tab, a brief can be drawn
  starting from FIG. 1's drawing, with no model: its shapes, labels and way up are kept, and the sheet's
  facts list each part to rename or delete for the new figure.

- **Drafting shows who performs each step, and leaves the choice to you.** When a claim's steps are read as
  falling to different parties, a note says which party performs which of its steps, in the claim's own words, on
  the Draft step, in the conversation and from `draft` and `bestpractice`. No claim is changed for a note: changing
  who performs a step can change what the claim covers, and needs support in your specification. To make a change,
  say what it is in the revision instruction and compare the result. The notes are kept with the matter while its
  claims are the ones they describe.

### Changed

- **The matter list, hidden, is one labelled row on a narrow window.** It reads "Matters" with *Show* beside it on
  one line, and the hidden strip in a wide window shows only its arrow.

- **The best-practices review's options and JSON name what it reports.** `draft --best-practice-review=false` skips
  it, in place of `--best-practice-loops` and `MAX_BESTPRACTICE_LOOPS`. `draft --json` gives `craft_notes`,
  `best_practice_flags` and `best_practice_shortfall` (why a review did not finish), with no `best_practice_loops`;
  `bestpractice --json` gives `claims_noted`, `craft_notes` and `best_practice_flags`, in place of
  `claims_flagged`, `defects` and `set_flags`. The limitation audit's suggestions in the conversation are notes too.

- **A figure whose drawing names an anchor with an empty mode is drawn with a lead** rather than refused and asked
  again.

- **A checking model of another family now reads each sentence of a chat answer** for a statement of an outcome,
  of why an amendment was made or whether it was needed, or of what a search shows about whether something is new
  or patentable, and the answer carries the matching note; an answer it could not read in full says so. Passages
  found by a search of the papers no longer carry a mark for holding a negation or modal word.

- **`license` and `activate` are the licence commands;** the `upgrade` command, which in every build said
  there was nothing to buy, is gone, and the next steps no longer point at it.

- **The command is now `patent-practitioner`,** matching the product's name, and its settings and matters
  live in `~/.patent-practitioner`. The first start of this build copies the folder an earlier build used,
  `~/.continuation-drafter`, and leaves the old one as it was, for you to remove when you are satisfied; if
  the copy cannot be made, the old folder stays in use and nothing is lost. The download names are unchanged
  for now, so an installed copy finds this release and updates as before.

- **Each drafted claim's comparison with the parent's claims is read by a checking model of another family,**
  limitation by limitation: which parent limitation a drafted limitation corresponds to, and whether it is the same,
  narrower, broader or recited differently. The program counts that reading into what each claim keeps, adds and
  narrows, so a limitation differing from the parent's in one verb, or negated, is shown as not kept. The reading is
  made once for the claims and kept with the matter; with no checking model to read it, each claim says it was not
  read. In the app the comparison offers **Read against the parent's claims**; `draft` reads it after drafting.

- **The judge's criterion of a claim reciting a concrete mechanism, rather than a bare result, is named
  `mechanism_concreteness`,** for what it scores. Its definition, its maximum
  of 15 and its veto are unchanged, and its prompt line no longer names a statute. `judge --json` reports
  its mean under the new name, and scores carry the rubric version `judge-rubric@1.4.0`; a report from
  `judge-rubric@1.3.0` or earlier names the same criterion `eligibility`.

- **The drafter is asked to say of an amendment what the claim is amended to recite,** the words that
  support it and how they differ from what a reference describes, and to leave the reason for it, and what
  it does to a rejection, for you to state. The reply sample opens on a run drafted that way.

- **A digest also writes an account of each part of the matter, kept with the digest.** Once a digest
  finishes, it writes a short account of each section of a paper, of each paper, of each round of the
  file history (what each side raised and how the other answered) and of the whole matter, with a
  sentence or two above that; each sentence cites what it rests on and is checked against it by the
  checking model, which passes a sentence joining what several of them say when they support it read together.
  They are shown where you read the digest by file. A digest therefore takes longer and makes more model
  calls than before, on the proposing and checking models unless Settings names others. Every sentence
  reports what a party stated; none is a reading of a rejection or a forecast.

- **A remote provider runs ten calls at once,** where it ran three: a panel's rounds, a reply's items,
  and now a panel's adversarial pass over each draft, both orders of every round of `compare`, each
  figure's parts in `figure brief`, and the papers a question finds to read again. On a model server you
  run it is still one at a time unless Settings, or the number the server declares, says more, and
  `CD_CONCURRENCY` still overrides both. Settings shows the number a provider runs at.

- **A run's usage counts any request a provider refused as rate-limited** (HTTP 429), each waited on and
  asked again, so a run says whether its calls at once met a limit.

- **The continuation sample opens with its embodiments found as well as its claims drafted,** one saved
  run each, said as such until you change them or run discovery again.
- **Untitled matters are named by their kind** ("Untitled reply", "Untitled continuation", "Untitled
  figures") in the matter list and on the start page, so two new matters can be told apart.
- **Dates read one way on every screen,** as "July 8, 2024", in the record panel, the action's heading,
  Papers and the claims each table names.
- **Buttons and file pickers look alike wherever they appear,** the conversation shows on a matter's
  steps only, the reference characters beside a figure are listed in number order, and the figure tools
  on Claims stand after the drafted claims.

- **Sizes are given in one unit everywhere,** the binary gigabytes a computer's memory is measured in,
  so a model's size and whether it fits this computer are worked out alike.

- **The specification's size on the Embodiments step says what it is:** tokens estimated from its
  length, beside the chosen model's window.

- **An address that names no page in the program says so** on the start page.

- **Each step opens with where it stands:** the papers the record holds and the dates not yet confirmed,
  the Office action's items, the claims it examined, how many items have an approach, a draft or a part
  waiting for your review, how many items the reply mentions, the embodiments kept and the claims
  drafted. A step with nothing to count yet keeps its description.

- **The start page, the empty steps and the quit screen are worded afresh,** more warmly and as
  plainly as before.

- **The models page says once when this computer's memory could not be read,** where each model's fit
  was blank.

- **Each sample opens on what the program made for it:** the reply sample on its drafted reply's review,
  the sample with a drawing objection on its action, the continuation sample on its claims and the
  figures sample on its figures. The continuation and figures samples now carry a saved run of the
  program, as the reply sample does: claims drafted by `qwen/qwen3.8-27b` with the critique of them, and
  FIG. 5 redrawn from its sheet on file by the same model, each saying so.

- **Papers shows each paper in its slot,** with its date, or says why the slot is wanted while it is
  empty; a pasted application shows in its slot too.

- **The start page belongs to no matter.** The title returns to it from anywhere, it offers the matter
  you worked on last to continue, and opening the program shows it.

- **Next steps read as one sentence each,** in order, with a failure's first step marked "Do this first".
  The advice to prefer a local model is given only while the model chosen is not one.

- **A matter's name in the sidebar uses the sidebar's whole width.**

- **The model list marks the model in use,** and the conversation's prompt fits the matter's task.

- **Each figure has its own tab,** beside New figure and The set, with the sheet on the left and its
  reference characters or its paragraphs of the specification on the right, each character marked where
  the specification names it. The tools under the sheet are folded by kind. A part that names others is
  shown as a group.

- **Every edit of a figure keeps its sheet the way up it was,** an edit of its source and a deleted part
  included; a model's drawing, redrawing or revision chooses the way up again.

- **A grouping that leaves statements out keeps its groups.** When a digest's statements are grouped
  across files, a grouping that leaves statements out of every group keeps the groups it formed, however
  many it left out; the record says how many, and those statements are shown by file. One that places a
  statement in two groups is still set aside. The record says how many calls the statements were grouped
  in.

- **A digest puts a statement whose negation reads differently from its passage's to the second model,**
  which shows it, or turns it into the passage's own words when it reads the statement as reversed. Such a
  statement was left out before any check, and on public file histories almost none reversed its passage:
  most were read as reversed only because of where a colon or a comma fell. A digest made earlier keeps
  what it showed. From this version on, a digest a later version made is read as it was; opened in
  v0.16.0 or an earlier version, a digest this version made is checked again under that version's older
  checks, which can leave out statements this version shows, and the marks you set on them.

- **A digest's sentence says where its passage stands.** On a claims paper a statement inside a claim says which
  claim recites it ("recites, in claim 8, that ..."), and one in the remarks after the listing says they are the
  applicant's remarks, so an argument is not read as claim text. On an Office action, a statement inside the
  examiner's discussion of a claim says which ("states, regarding claim 6, that ..."); where that cannot be told,
  the sentence names none.
- **A withdrawn claim your reply amends is checked as amended.** When your reply changes a withdrawn
  claim's text, every check that reads an amended claim reads it too, whether you typed it as withdrawn or
  with no status: its support, the placeholder terms it adds, the statements of its support and what
  distinguishes it, proofreading, a rewritten dependent claim, entry after a final action and the
  interview summary.

- **Checks and scoring run in the conversation.** Finding a claim set's defects, reviewing its craft,
  reporting the limitations it does not need, and scoring it on a panel of models are each asked for in
  the conversation, where their result is kept with the matter; panel scoring is also the `panel`
  command. The local interface's separate request routes for them, and a chat turn that waited for its
  whole answer, are retired.

- **Reference characters are placed about ten times faster on a busy figure,** so an edit on a figure
  with many parts answers in seconds. A drawing asks for at most 150 reference characters, words and
  section lines to be lettered; a model's drawing past that is sent back to be drawn with fewer, as for
  any other limit.

- **A figure sheet and its copies hold the drawing alone,** as a filed sheet does: the PDF, PNG and SVG,
  and the copies for Inkscape and Visio. The maturity notice is at the foot of every screen of the
  program, the Figures tab included.

- **The facts measured over a set of figures are folded** under one line, beside each sheet's own.

### Fixed

- **When a revision changes a claim's wording, the claims that depend on it change too.** The revision also rewrites
  each dependent that used the old wording, or removes it when what it adds has no support once the wording changes.
  The claim and its dependents change together or stay as they were, and the progress log says when a change could
  not be made. A whole-set revision you did not direct changes only the claims the critique flagged and the claims
  that follow them.

- **The critique's suggestions keep what a claim is about and use the specification as it stands.** For a claim the
  specification does not describe at all, the suggestion is to remove it.

- **A claim the revision finds unsupported is removed by the program, and every other claim keeps its place.** The
  revision's other changes are kept, the claims left are numbered from 1, the claim numbers they name are updated,
  and a claim that depends only on a removed one goes with it. The progress log names each claim removed. Where that
  cannot be done safely, or a claim is one you reviewed, every claim is kept and the log says why. A revision you
  direct that leaves anything but a claim in a claim's place is not used, and the log says so.

- **Your work on an item follows it when the action is read again.** A re-read that words an item's heading,
  claims or ground differently now carries the item's review mark, the notes you put on it and the passages you
  saved to its rejection, as it already carried its approach and drafted parts. A mark left on an item the new
  reading no longer states is listed with the other earlier work, to move or discard.

- **A provisional specification drafts in full with a thinking model at a remote provider.** Every
  step of the provisional task (the knowledge guide, each section, the questions, the answer round, the
  rewrite and suggestion steps and the checking model) now asks for no reasoning unless you name a
  reasoning effort, as the digest's steps do. A thinking model left to its provider's default could
  spend its whole answer thinking, so a section came back empty and was shown as silent. A model that
  does not take the setting is asked without it, and an effort you name still reaches every step.

- **A rejection an Office action withdraws is read as withdrawn in that action.** When an action
  takes back a ground the earlier action stated, a checking model reads which of the action's own items
  and of the earlier action's items each such sentence withdraws. A withdrawn item is no longer listed
  among the action's rejections to answer, the record's account lines say the ground was withdrawn in
  that action, and the comparison with the earlier action shows the examiner's sentence beside the item
  it withdraws. The checking model is one of another lineage than the model that read the action (the
  digest's verifier unless you choose one); where none can read an item, the item stays as read. An
  action read before this is read for its withdrawals the next time its papers are read, without being
  read again whole.

- **A document's text that imitates the markers the digest puts around it stays the document's text** when it is
  sent to a model, however long the run of characters it uses. Before, a long enough run could leave one of the
  markers whole inside the text.

- **A model you load in LM Studio under your own identifier has its context window read from LM Studio,**
  as one loaded under its model name already did. Before, the program found
  no stated window for that name and measured it with test prompts before the run began.

- **Chat, skills, a reply's items, record readings and figures follow `CD_REQUEST_TIMEOUT_SECONDS`
  and `OPENROUTER_BASE_URL`,** as drafting and revising already did. Before, they used the built-in
  per-call deadline and sent OpenRouter requests to its public address whatever the variable said.

- **A model distilled from another reads as the model it was distilled from** when the program keeps a
  model from scoring work by its own family. DeepSeek's R1 distills (`deepseek-r1:14b` and `32b` on Qwen,
  `70b` on Llama, and the hosted `deepseek-r1-distill-qwen` and `-llama` models) were read as DeepSeek by
  their names; they now read as their base model's family, in every form the name comes in: a hosted name
  such as `deepseek-r1-0528-qwen3-8b`, and a bare name as a local server reports it, such as
  `DeepSeek-R1-Distill-Llama-70B`. An R1 tag or name whose base is not stated reads no family, and the
  scores say so, as they do for any model whose family cannot be read.

- **`export` now writes a PDF when `--out` ends in `.pdf`,** as the help says the format follows the
  file's extension; before, a `.pdf` file without `--format pdf` held a Word document. And a PDF
  exported with no `--title` is headed "Draft continuation claims", the default the help names, as
  every other format already was; a blank `--title` takes the same default in every format.

- **What a run cost now includes the calls a provider charged for and the run could not use,** and
  the companies that read the specification include those calls' hosts. A model that spends its
  whole output limit reasoning, repeats itself until the limit stops it, stops at the limit mid-answer,
  answers with nothing, or is found to have read only part of what it was sent is still billed by the
  provider; such a call now counts in the cost line and
  the "sent to" line, including on a run where every call ended that way, which before showed neither.

- **The claims step lays out the examiner's citations only for a rejection over a reference;** a
  rejection under 35 U.S.C. 101 or 112, or for double patenting, shows no table, where a table could
  carry another rejection's citations.
- **A claims paper's printed margin line numbers are no longer read as words of its claims.**
- **The action's summary counts every kind of item it states,** requirements included, the same on the
  action step and in the Word report.
- **An action whose text states no period for reply says so** in the matter's header, the matter list
  and the action step, rather than showing no date.
- **The conversation's count of the file history matches Papers,** and says which papers are not read as
  text; a record holding none it lists shows no empty Prosecution record panel.
- **The way back from Models and Settings names the matter it returns to,** a rule quoting a quoted
  word reads with single inner marks, the claims list beside the draft no longer cuts a word or a
  number short, and a tab's progress count shows on every step.

- **A PDF prints every character its font holds, and names one it cannot print.** Curly quotes,
  apostrophes, dashes, the ellipsis and the other punctuation of the PDF's built-in font are printed as
  written. A claim holding a character that font has no shape for, such as a Greek letter, a
  mathematical sign or an arrow, is not printed with another character in its place: no PDF is written,
  and the message names the character, the claim and its position, with steps to export as Word, which
  keeps every character, or to write it another way.

- **Punctuation in more PDFs reads as written.** A PDF you add whose fonts carry only a standard
  Windows character set, as some word processors and this program's own PDF export write it, reads
  its curly quotes, dashes, ellipsis and similar punctuation as written.

- **A drawing sheet in a Word document says it is a preview.** A sheet set after the claims or a reply in
  a Word document is shown smaller than its full size, and its caption now gives the percentage and says
  the sheet's PDF is drawn at full size. An A4 sheet leaves its caption room on the same page.

- **The start page no longer shows the last matter's Prosecution record,** and a matter's own files no
  longer carry over to the next matter opened.

- **A sample's dates are counted as if its reply were filed on time,** on the last day of its period, and
  say so, where they counted a filing today against an action years old.

- **In dark mode, date pickers, file inputs and every menu follow the theme.**

- **A paper's date says when you entered it** ("Date entered by you.").

- **One claim is counted as 1 claim.** A claims paper or a claim group that holds a single claim is
  counted as "1 claim" in its line, and a rejection, an item or a list that names a single claim reads
  "claim 4".

- **A long rejection is one line.** In a digest read by level or by file, a rejection, objection or
  requirement that runs over a long stretch of its paper is shown once, with all its statements under it.

- **A claim group's heading says what each claim prints.** A claim that refers to a later claim is named
  with the number it prints, and a claim printed without words, such as a canceled claim, is named as
  referring to no claim rather than counted among the dependents.

- **Added words are dated to the claims paper that added them.** Words added beside a deletion in double
  brackets, or in a new claim's opening words, are placed in the claims paper that added them, not in a
  later one that prints them again.

- **Papers with no date are not counted as a round.** The matter's count of rounds opened by an action
  leaves them out whatever their order, and they are listed in the record's order. A ground of rejection
  that an action with no date also states is said to be stated in earlier actions and in actions with no
  date, not in earlier actions only.

- **A changed file's statements are shown by file.** In a digest's *By file* view, a file changed since
  the digest read it shows its statements as their passages and says it changed, where it showed none.

- **Each round keeps its own account.** On the matter page, two rounds opened by actions of one kind on
  the same date each show their own account.

- **An Advisory Action is not read as the latest rejection.** The matter's account names the final action
  before an Advisory Action as the latest action that rejects claims, and lists a rejection the Advisory
  Action's reading holds as stated after it.

- **A file no longer in the matter shows its statements by file.** In a digest's *By file* view, a file the
  digest read that has since left the matter shows its statements as their passages and says it is gone.

- **By file keeps the marks you just set.** A statement flagged or checked while *By file* was loading is
  shown with its mark, not as the view from before it.

- **A note named with a period is read by its headings.** Your own text, pasted or given as a text file,
  opens onto its markdown headings whatever its name, such as "Call with Dr. Smith"; a Word document or a
  web page keeps its own.

- **A digest run on a model through OpenRouter, OpenAI or Anthropic checks its statements.** Its
  checking, group-checking and note steps now name the fields of the answer they ask for, so a
  provider's model answers in the shape the program reads; the checks had stopped after three
  batches, and a grouping could come back empty.
- **A turn in the conversation that did not work no longer stops a later one being acted on.** Starting
  a digest or approving a plan from a later answer works at once, where it asked for a reload.

- **The drawing editor draws a pasted SVG without running anything in it.**

- **Editing a figure keeps its sheet the way up it was, and the labels you did not touch where they
  were.** Moving, pinning or releasing a label, renaming a reference character and undoing hold every
  other label in place unless the label you moved now meets it. A changed drawing is laid out afresh.

- **Pinning a pinned label, or moving one to where it stands, keeps no new version,** so it costs no
  undo step.

- **A continuation's only figure is listed as "the single view",** as its sheet prints it.

- **Reading the briefs again keeps the briefs you described yourself.**

- **A figure job the page loses track of is named,** and a hint says why labels cannot be dragged while
  a figure's run is going.

- **A Visio copy's words keep their size when Inkscape imports it.** A flowchart's or block diagram's
  `.vsdx` copy, imported into Inkscape, now sets each box's words, the sheet number and the figure label at
  the sizes the sheet uses, where every label had come out at one small size. Inkscape's Visio import sets a
  box's lines on one line, so the SVG copy for Inkscape remains the one to finish a sheet in Inkscape.

## [0.16.0] - 2026-11-15

### Added

- **The matter and each round as the program reads them, beside the record.** The matter page's
  Prosecution record opens onto the matter as the program reads it from the papers and their readings,
  and each round heading onto that round's account, every line opening onto what it rests on; no digest
  is needed. A digest's *By file* view opens each file onto its rejections, claim groups and headings, and
  each of those onto the digest's statements with the file's own words, in place of the *By level* view.
  Your own files for the matter are a group of their own, and a file of yours given as markdown or plain
  text, or pasted, opens onto its headings.

- **A digest of many files grouped across them.** When a digest's statements are too many for one grouping
  call, they are grouped in several calls, each holding whole files in the order the files are listed, so
  a question can gather statements from several of your notes at once. The record says how they were
  grouped, and names any file too large to group.

- **Drag a reference character on the sheet.** A reference character, word or numeral is dragged where it
  goes and pinned where it is dropped, its lead reaching the side of its own part nearest it; the label
  tools below the sheet do the same from the keyboard or by millimetres. The chosen figure now opens at
  the top of the Figures tab, its editing tools right under its sheet, with what was measured and how it
  was made folded beneath; a figure just drawn is brought into view.

### Changed

- **A reference character stands outside its part.** A character's lead now ends on the side of its own
  part nearest the character, wherever on the part's outline that is, so a character beside a box, a
  column or a housing leads to the near edge rather than across the part to one fixed point, and stands
  in the open paper rather than inside the part. On 40 sheets drawn by eight models, leads crossed 614
  drawn lines where they had crossed 980, and the measured collisions went from 6 to 2. Placing a sheet
  takes about a third longer.

### Fixed

- **A specification headed in sentence case has its figures read.** *Read a brief for each figure the
  specification lists* reads a list of figures under "Brief description of the drawings" on a line of its
  own, as a word processor's draft often heads it, and under "DRAWING FIGURES", with Windows line ends
  too. When no list is read, the reason and what to do now stand beside the button, not only in the
  screen reader's announcement.

## [0.15.0] - 2026-11-14

### Added

- **Edit a figure on its sheet.** On the Figures tab, *Edit the drawing* draws the figure's shapes over its
  sheet: click a shape and drag it, drag its handles to resize it or move its points one by one, or move
  it with the arrow keys; pick whole parts to move, turn or flip a part with its reference character's
  point; add a line, rectangle, ellipse or polyline to a part, change a shape's line, move it to another
  part, and type exact numbers. A flowchart's or block diagram's *Edit the diagram* is a form of its boxes,
  connections and flow, laid out again by the program. Each edit is kept as the figure's next version,
  lettered and measured again, and *Return to the version before* undoes it. Both views and the source
  as text edit one draft, with one Undo and Redo across them. Zoom in up to eight times with the buttons,
  Command or Control with the scroll wheel, or a pinch, or zoom to the selected shape; choose a reference
  character to select its part and pick from the shapes it is drawn with; and set a shape's or a part's
  place and size on the sheet in millimetres. A draft not yet kept is held in this browser and offered
  again after a reload, the draft says which version it was made from, and an edit that does not fit its
  sheet says why beside the editor while the draft stays open. A flowchart the model drew too large for
  its sheet opens in the form, to shorten its words or change its flow and keep it with no model. Copies
  for Inkscape and Visio are still offered, under *Export to another program*, and are made from the kept
  version.

- **Figure edits that keep newer work.** An edit is kept only over the version it was opened from, a
  diagram that did not fit its sheet included, so an edit opened earlier never replaces one kept since.
  While an edit is being kept, its draft and controls wait for the answer. Showing a figure offers an
  unkept edit this browser holds, to open or drop, and closing an edit in one tab never removes a copy
  another tab wrote. The label, rename, delete and return controls wait while an edit is open, since each
  makes a version of its own. Return to the version before is offered only where a drawn version comes
  before, and clicking the figure shown, or drawing, redrawing, putting back or importing another, keeps
  an open edit with its own figure and asks before leaving changes.

- **A digest read by level.** A digest's new *By level* view starts from the matter as the program reads
  it from the papers and their readings: the actions in order, the grounds the latest action that rejects
  claims states and those only earlier actions stated, and the claims' changes across claims papers. Each
  round opens onto its files and what each action states of the claims, each file onto its rejections,
  claim groups and headings, and each of those onto the digest's statements, with the file's own words
  beneath them. Where the program's reading of an action recorded no statement of the claims' status, the
  round says so. Each line of the matter's and each round's account opens onto what it rests on: the
  papers it reads and, where it was read from particular words, those words, marked when they could not be
  verified against the paper. A paper the digest could not read, such as one with no text or one whose
  reading failed, is named in the accounts as not read, with the reason.

- **Figures drawn from what the specification says.** A figure read from the specification now starts
  from a description the model writes out of the paragraphs that discuss it, so a flowchart carries the
  steps the specification states, and you can read that description with the figure. If the description
  cannot be written, the figure is still drawn, and the program says so.
- **Your own words on how a figure looks.** A box on the brief, or `figure draw --said`, takes which way
  the figure is viewed, where the parts sit and the outline of a part, and the model follows them.
- **A fuller parts list to check.** A flowchart's brief lists every numbered step, other figures offer
  the further parts their text names, one click from the list, and the form flags a part your words name
  that the list lacks.
- **Your words go straight to the drawing.** A drawing other than a schematic is drawn from your words
  and the specification's sentence about it, in less time. A schematic, flowchart or block diagram is
  still drawn from what the specification says. The model draws what your words say, so name each part
  you want drawn, including one with no reference character, and say which lines, if any, are broken.
- **A mechanical drawing from your picture.** `figure redraw --spec`, and a redraw from the Figures tab,
  now read what the specification says about the figure, as a draw does, and redraw from the picture
  you give: a rough sketch, a photo of one, or a figure on file. In the runs measured, a rough sketch made
  a better starting point than words alone. The Figures tab opens a drawing's redraw from a picture
  first. The model draws what the picture shows, so put every part you want in the picture.
- **Redrawing from a picture, made safer.** On the Figures tab a picture and the consent to send it are
  cleared once a figure is redrawn and when another matter opens, and consent holds only for the model it
  was given for. A one-box flowchart is refused before any model is asked. A redraw that comes out close
  to blank points you at the picture.
- **Figures on a model that always reasons.** A figure is drawn with no reasoning, and a model whose
  provider lists its reasoning as mandatory, such as `google/gemini-3.1-pro-preview` or
  `openai/gpt-oss-120b` on OpenRouter, is now sent the lowest reasoning it takes instead, and the run's
  record says so. Any other call that asks for no reasoning does the same. A model that reasons takes
  longer and its reasoning is charged as output.
- **A figure folder anywhere you name it.** `figure draw --out` and `figure redraw --out` now make the
  folders above the figure's folder, as `figure brief --out` does, before any model is asked.
- **A suggested model for figures.** `continuation-drafter models` names the local model measured best for
  figures that fits your machine, a figure command run with no model names it, and the Figures tab shows it.
- **Lead lines that reach their parts.** Each reference character now has one lead, and it ends on the
  part the character names. Leads are gently curved and about three character heights long where there
  is room, and characters stand outside the view where they can. The sheet check says how far a lead
  that misses its part is from it.
- **Numbers inside flowchart steps, and an arrow for the whole figure.** Each step of a flowchart and each
  block of a block diagram now carries its reference character underlined inside it, under its words; a
  diagram too tall for that keeps its characters on lead lines and says so. A figure's own number, where
  the drawing groups every part under it, now stands just outside the view on a freestanding arrow.
- **Parts that meet are hatched apart.** In a section, two different parts that meet are now always hatched
  in different directions, or one is cross-hatched, as the drawing rules ask. The sheet's facts say each
  part whose hatching the program changed.
- **Words that give way to their numbers.** A word on a drawing that names a numbered part, and finds no
  room at that part, is left off, and the part is read by its reference character; the sheet's facts say
  which words, and by which numbers. A word that names nothing numbered, such as where a line leaves the
  sheet, is always lettered.
- **See what a draw will use before it runs.** On the Figures tab, each brief can show what the model will
  be given: whether the specification is read first and how much of it, that no paragraph names the
  figure, or that your words or your edited description stand in its place.
- **See the picture before a redraw.** The redraw form shows the picture it will start from, the figure cut
  from its page and turned as you chose, before any model is asked. A redrawn figure shows the picture it
  came from, and the figure laid over it, beside its sheet.
- **Each stage of a figure said as it runs.** A figure's progress names its stage: preparing the picture,
  reading the specification, drawing, and, when the reading could not be written, that the figure is drawn
  without it.
- **Wholes made of parts, set from a list.** On the brief, a whole's parts can be picked from the brief's
  own reference characters; wholes that would hold each other in a ring are flagged as they are set; and a
  line says how each whole will be drawn. Choosing another figure while its source holds edits not yet
  kept asks before leaving them.
- **Editable copies that keep wholes together, and sheets that keep their size.** In the editable SVG, the
  boxes inside a whole are grouped inside it, so moving the whole moves them. The PNG sheet records its 300
  dots per inch, so a word processor places it at its size on paper. In the Visio copy, a freestanding
  arrow reaches its part and every shape has a name of its own.
- **A part given as a lettered range.** A part the specification names as a range, such as "processors
  440A-N", is listed with both ends of the range.
- **The crowding check sees strokes that run together.** Two strokes drawn so close that their lines merge
  when the sheet is reduced are now reported, where before the check saw no gap between them and passed.
- **More drawing sheets read.** A drawing paper whose text is set in a font with no character map, but whose
  encoding names each character, is now read by those names, and a figure label a file stores in pieces
  ("FIG", ".", "1") is read as one label. On the 999 sheets of 40 public applications' drawing papers, the
  sheets with no figure label read fell from 120 to 81, and those pages' reference characters are read too.
- **A redraw from a sheet whose label cannot be read.** Asked to redraw one figure from a sheet that names no
  figure the program can read (a handwritten label, say), the program now sends the sheet's whole drawing and
  says so, where before it stopped; the picture shown before the redraw lets you check it holds that figure
  alone. A sheet that names other figures and not the one asked for is still refused, naming those it does.
- **A figure kept when asking for a better one goes wrong.** When the program asks the model to correct a
  drawing's size or contents and the answer comes back unusable, the drawing it asked about is now kept as
  the figure, with the facts it was asked to correct still stated and a line saying why, where before the
  whole figure was lost. This holds for drawing, redrawing and revising a figure.
- **Revisions that say what they did.** A revision that comes back unchanged is no longer kept as a new
  version: the figure stays as it was and you are told so, and when the change needs a part the brief does
  not list, you are told to add it to the brief. An edit of a figure's source lists what it changed,
  including words on a drawing, its section lines and which way a flowchart runs.
- **Sheets that read upright.** A figure is laid out on an upright sheet whenever it fits there, so a
  sheet is read without turning the page. A sheet is turned on its side only when the figure does not
  fit upright, or, for a drawing, when its reference characters would crowd upright and fit turned.
  A figure already drawn shows upright the next time it is opened.
- **A figures sample to try.** Try the sample on the figures task now opens a public application's
  specification and its drawings, so a brief is read for each of its thirteen figures and a sheet on
  file can be redrawn.
- **Edits that stay with their figure.** A figure's source opened for editing is saved to that figure,
  whatever is chosen meanwhile, and an edit or a revision made from a version that has since changed is
  refused with the version to start from, so neither replaces newer work.
- **Figures that keep what you gave them.** A description you change is drawn as you wrote it; a
  specification that reached the program as one long line is still read for the figure, and the command
  line says when no paragraph names the figure; a connection a box round its parts would hide is drawn
  with the parts beside it; a ring of parts inside each other is refused, naming them; and setting a part
  aside takes it out of the boxes that held it. A redraw from a sheet on file uses the sheet you chose.
- **Reference characters that stay marked.** A character moved a little off its place keeps its underline,
  the sheet check reports any character with neither underline nor lead, and the Visio copy keeps a
  subscripted character a subscript.
- **Parts named by an abbreviation, read with care.** When a number is named both by capitals and by
  words, such as a steel grade and a spring, the part is the one the words name.
- **The Visio copy** names its typeface, and on a sheet turned on its side its top-margin label runs
  along the margin.
- **Next steps that point at the cause.** A figure that comes out close to blank now points you at your
  words on it and at redrawing it from a picture; a flowchart with no room on its sheet, at splitting it
  or shortening its words; and a figure with no part marked, at its parts list. A specification whose list
  of figures cannot be read says what is read for, a heading such as BRIEF DESCRIPTION OF THE DRAWINGS
  over lines that each open with their figure, rather than that the figure is not listed.
- **Box words that read evenly.** The lines of words in a flowchart or block diagram box, and a word
  broken over lines on a drawing, now stand an even distance apart whatever their letters. A box can be
  a little taller for it, so a flowchart that only just fitted a sheet may now be refused for room, with
  the advice to split it. In a block diagram with parts inside parts, a whole's reference character
  stays underlined on it when a connection crosses where it would sit.
- **Which local model to use for figures.** `docs/models.md` names `qwen3.8:27b`, measured against
  `gemma4:31b` on two sets of public figures, with what each drew.
- **Block diagrams with parts inside parts.** A box you mark as made of other parts is drawn round them.
  When that would not fit on the sheet at the required lettering height, the parts are drawn beside it,
  and the figure's record says so.
- **More parts found.** The brief reads parts named by an abbreviation, and a description placed before
  the brief description of the drawings.
- **A flowchart or block diagram needs two parts or more.** Each box is a part with its reference
  character, so a list of one is refused before any model call, with what to add. A specification that
  numbers no steps leaves you to number them on the brief.
- **Copies to finish in your own drawing program.** From a figure's page, or `figure export`, an SVG for
  Inkscape with each part in a named group and its words as live text, and a flowchart or block diagram as
  Visio boxes and connectors. An edited copy stays outside the program: the checks and the record of how
  the figure was made do not follow it.
- **Block diagrams that nest.** A part the brief marks as a whole is drawn as a box round its members, each
  box carrying its reference character underlined beneath its words.
- **The page answers only your own browser.** The program signs in the browser it opens, and its
  server answers only a browser signed in that way, so on a shared computer another account cannot read
  your matters. The address that signs a browser in is never shown where other accounts on the computer
  can see it, and opening the program again first checks that the copy already running is your own
  before signing your browser in to it. A bookmark and a page left open stay signed in. If a browser is
  not signed in, the page says to open the program again. When the program cannot open a browser, and
  with `serve --no-browser`, it prints an address that signs a browser in, once and within two minutes.
  The README says what the sign-in protects (other accounts, and web pages in your browser) and what it
  does not (programs your own account runs, or a server another account runs on this computer that your
  browser is led to open). If a copy of an earlier version is still running, this version opens beside it
  and says so; press Stop on the earlier copy's page.

- **Support holes repaired on request.** `panel --repair-holes <folder>`, with an adversary named, gives
  each draft's support holes to the first panel model for one revision and writes each repaired set to
  the folder as a draft of its own, beside the one scored: the panel's scores describe the drafts as you
  gave them. It says for each draft what its holes led to, and that the holes after the revision were not
  checked again; a draft the adversary did not assess is said to be not assessed.

### Changed

- **A rejection's ground keeps its subsection.** The program's reading of an Office action now records a
  rejection's ground at the precision the examiner states it, such as 35 U.S.C. 112(b) rather than 112,
  wherever the action names a subsection or paragraph.

- **A stopped digest keeps more of its work.** A digest resumed after an update that changes only how
  statements are checked or grouped now reuses the statements already proposed for each window, rather
  than reading every window again. A digest stopped before this release reads its windows again once.

- **A drawing sheet holds the drawing and nothing else**, in every format, and the PDF is one page per
  sheet. Reviewing each sheet is yours to do, as it is for everything the program drafts.
- **A flowchart stops and says why when the specification cannot be read for it** and you have added no words
  of your own, since its one sentence names no steps. A chart too large for its sheet says how to split it.
- **The work has room at every window width.** The matter list sits beside the work from a 1200
  pixel window and the next-steps panel joins it from 1640; between them the panel sits under the
  work, so every step's tabs are in view.
- **One caution about dates on each screen.** The dates on The action carry it, and the matter's
  header carries it on the other steps.
- **Settings and the model page stand alone**, with one link back to the open matter.
- **A drafted part of a reply is named by what it is**: an argument, an amendment, a statement. The
  summary of a drafted reply counts them by name, and the button that drafts an item reads "Draft the
  response". A quotation the program could not match is labelled "not matched on the page".
- **One line says how to get a model.** With no model chosen, each step and the first screen show what
  to do next on this computer: start Ollama, or download the model measured for it, with a button for
  that and one for a key or the other choices.
- **Settings has two levels.** Settings for a model server you run yourself, the models a digest
  uses, and what the build assumes are folded under "Model servers and advanced". Nothing was removed.
- **The Office action sample opens with a reply already drafted**, so you can see what drafting
  produces before installing a model. It is one saved run of the program by an open-weight model,
  labelled with the model and the day; each part waits for you to add, edit or dismiss it, and drafting
  an item again replaces it with your own model's. Its first rejection is now matched on the page.
- **Shorter screens.** The first screen, the conversation's closing note and several hints say the
  same things in fewer words.
- **A matter opens showing its own steps from the first moment**, and an address inside a matter that
  names no step opens that matter's Papers.

- **The welcome notice is one line.** It says the program sends anonymous usage stats, never your
  work or your clients', and links to the privacy policy, where the details are.

### Fixed

- **A digest's counts follow what it shows.** A digest's counts of statements and passages match what it
  shows after files change or after it is checked again on opening, and quotations refused when a file
  returns are counted. When a limitation's words were added, and in which claims paper, is read from the
  text each uploaded claims paper's pages show, in the digest and in the File history timeline alike.
- **An analysis the program cannot read is asked again.** When the analysis of a specification comes back
  in a form the program cannot read, it now asks the model once more, and if the second answer cannot be
  read either, the run stops and describes both answers, rather than reporting that no direction was
  found. A specification read in parts no longer reports that nothing was found when one of its parts
  could not be read.
- **Claims read from the record, read more carefully.** A claim printed only as its number and status,
  such as "2. (Canceled)", is no longer read as an independent claim, and a claim that refers to itself or
  to a later claim is still counted as dependent but no longer shown as depending from that claim.
- **The claim listing shows every change.** When your proposed claim differs from the claim as pending
  only in where a space falls between two words, such as "a synchronous" against "asynchronous", in a
  space inside a number, as in "1 0" against "10", or in one letter for another that a scan could mistake
  for it, such as "tall" for "tail", the reply's claim listing shows it as currently amended with its
  markings, where it could list the claim as unchanged with its earlier text. Spacing between a number
  and a word, or beside a mark, still reads the same. A paper whose text ran two words together now shows
  as a change in the listing for you to review.
- **Each judge score goes to the claim it names.** When the judge scores a claim set, each score now goes
  to the claim the judge named for it. A claim the judge skipped is shown as unscored with a note saying
  so, every other score stays with its own claim, and answers naming no claim in the set are left out and
  counted in the run's summary. A draft numbered from a number other than 1 is scored in full whether the
  judge answers by the claims' own numbers or by their places, and a judge that numbers no answer but
  gives one for each claim is taken in order, and the run says so.
- **A critic that lists no claims is not a clean review.** When the critic, or the best-practices critic,
  answers a claim set with a reply that lists no claims, the program asks once more, and if no review
  arrives it says no review was made, rather than reporting no defects. A drafting run keeps its claims
  as they stand and says they were not checked, and an instruction you gave is still applied.
- **A digest that draws nothing says so.** When a digest runs to its end and no window of its files gives a
  statement or a passage, its turn says it drew nothing and is empty, names the step that proposes
  statements when that step gave nothing usable, and suggests another model for that step, where it said
  the digest had finished with no statements. When the second model read none of the sentences written for
  the passages, the turn now says that, rather than that none passed its reading. A digest whose files were
  all taken out of the matter while it ran says so, rather than that it drew nothing.
- **A withdrawn claim you change is marked in the claim listing.** When your proposed claims change the
  text of a withdrawn claim, the reply's claim listing and its Word export show it as "Withdrawn -
  currently amended", with the changes underlined and struck through against the claim as pending, as
  37 CFR 1.121(c)(2) asks of a withdrawn claim that is being amended. A withdrawn claim you keep as it
  was is still listed "(Withdrawn)", clean. A withdrawn claim you change is checked as an amended claim
  (its support, its terms, its statements) whether or not you type its status, and a withdrawn claim
  pending with no text of its own shows the text you propose as added. Claim listings that write the two
  statuses joined by "and" or a comma, or "Withdrawn - Previously Presented", are now read as withdrawn.
- **A figure's edits are kept whole.** Renaming a reference character across several figures now
  changes every figure or none, and a figure whose last save was interrupted can still be edited. An
  edit that cannot be saved on this computer says so, with steps about the disk.
- **A picture sent off this computer is always asked about first.** When your local model server runs
  on another computer, redrawing a figure from a picture asks for your consent first, as a remote model
  does, and the figure's record names that server. When the specification was read for a figure on a
  model off this computer, the figure's record says the specification's paragraphs were sent too.
- **The parts a model proposes, and the description it writes, are checked.** A brief whose proposal
  names no part says the model chose none. A description that names none of the figure's reference
  characters is recorded as a reading that failed, and the figure is still drawn. Your own words and the
  specification's description now both reach the model whole, and a description shortened to fit is
  said on the figure.
- **Figures numbered once each.** A new figure with no number of its own never takes the number of a
  figure you took out of the set, a rename reaches figures taken out of the set, and a revision that
  finishes after its figure was taken out is kept with it.
- **The continuation's .docx is written when one figure cannot be.** A figure whose saved drawing cannot
  be made again is left out of the claims .docx, which says which figure and why; the drawing sheets
  download names that figure instead of failing without one.
- **Return to the version before shows only where it works**, and a revision asks the model about only
  what the revision changed.
- **A claim printed withdrawn and currently amended keeps both words.** Where a claims listing prints a
  claim as "(Withdrawn - currently amended)" or "(Currently Amended - Withdrawn)", the claims the program
  reads from that paper now keep both, and a digest's file line names the claim as withdrawn and currently
  amended.
- **A model offered only as a preview can be chosen.** A model a provider offers only as a preview
  or experimental build, such as `google/gemini-3.1-pro-preview` on OpenRouter, is in the model list,
  and in the list for redrawing a picture when its provider says it reads images. A preview is still
  left out beside the model it previews, and a `:free` or `:batch` listing beside nothing.
- **Your saved model is selected again, or the page says why not.** A remote model you chose, from a
  provider's list or typed by hand, is selected again when the page opens while its provider is set
  up. When a saved model cannot be used (its provider has no key or is turned off, or the model is
  not on this machine), the model page says which model it was, why, and what is selected instead,
  and the model chip is marked until you choose.
- **The model list offers only models that write text.** An installed embedding or decision model
  is left out of the list and is never chosen by default, and a line under the list says how many were
  left out and why. A request for text to such a model, from the command line or a saved setting, says
  that the model does not write text and that choosing another is the remedy.
- **A digest uses only models that write text.** A model Ollama lists as able only to embed or decide,
  such as an embedding model, is never chosen as a digest's checking model, and choosing one for any
  step in Settings is refused before the digest starts, with the reason.
- **A digest with no checking model saved checks with a measured model.** Of the models on this
  machine from another maker that fit its memory, it takes the first of those measured for drafting in
  the local model guide (`docs/models.md`), and the largest only when none of them qualifies.
- **A digest reads a model's maker from Ollama whatever its name's shape.** With Ollama chosen, a model
  installed under a namespace (`namespace/model:tag`) is read by the family and weights Ollama reports,
  so a checking model of the same maker is refused whatever it is named.
- **A digest's flags and views keep what they show.** A flag on a group and a flag on its question are
  kept apart, and both appear in the Word export. A rechecked digest's map of what the reading reached
  counts only the passages it still shows. The sample tab shows the sample each time it is opened, and a
  digest that finished while the page was away is found again in the matter.
- **A digest's group check is applied only when it answers in full.** A group the second model answered
  without saying which members do not belong keeps its question marked as unchecked, and a group of one
  whose member does not answer its question takes the program's neutral label.
- **A model on Ollama's MLX engine is listed with its size and window.** Ollama's model list leaves
  them out for such a model, so the program reads them from Ollama's model details: the model list
  sorts it by its size and shows its window, and a digest reads its maker from the family Ollama
  reports.

## [0.14.0] - 2026-11-08

### Added

- **Usage reports.** The program now reports how it is used, so the tool can improve from real
  use: which steps run, how long they take and whether they finish, with the hour of use and the time
  zone, under a random install number that is not tied to you. A report never carries a
  specification, a claim, a file name, a matter, model output or an error message. Nothing is sent
  until the welcome notice in the web interface has been dismissed. Offline mode keeps the reports on
  this machine and sends them later; `DO_NOT_TRACK=1` stops reporting and deletes what is stored, and so
  does a licence or the `ForceOfflineMode` policy. `continuation-drafter telemetry show` prints what is
  waiting to be sent.
- **Patent figures, for utility applications.** The opening page offers a third task, Make patent
  figures, beside a reply and continuation claims, and every matter has a Figures tab. A figure starts
  from a brief: what the figure is to show, read from the figure the specification's brief description
  lists, or from a description you type, with each part's reference character and the passage that
  names it, for you to edit and confirm. A model on this machine draws it by default; you can choose
  another, and the program asks before a matter goes to a model off this machine, as drafting does.
  Revise a figure with an instruction of your own, or edit its source by hand, and redraw a figure from
  a sheet on file, a cited reference's figure or a picture you upload, including a colour figure; a
  picture is sent to a model off this machine only once you agree to it on screen. Every reference
  character, lead line, lettered word and number on a sheet is placed by the program, and each sheet
  comes with a list of facts about it, each with the part of 37 CFR 1.84 it concerns quoted. The tab
  shows each sheet at its printed size and at two-thirds, with any label set closer than usual or
  forced into place marked, the reference characters as a list tied to the sheet, the brief and the
  passage, a table of the reference numerals across the figures, and draft "FIG. n is" lines. Review copies (PDF, SVG and
  PNG) carry the maturity notice; once you record that you have reviewed the sheets as they are now,
  they can be written without it, and a change to a figure withdraws that record. The claims in Word
  carry the drawn figures. Each figure says which model drew it and where it ran; its shapes and
  arrangement are the model's, for you to judge against the invention. Design and plant applications
  are not covered. Try the sample with the valve application's specification.
- **Checks on the drawings on file.** The reply's check panel and the continuation's Claims tab show
  four checks on figure numbers: a figure the specification refers to and its brief description of the
  drawings does not list, a listed figure the specification does not refer to, a figure labelled on a
  drawing sheet and not listed, and a listed figure on no sheet read. Each is shown with the rates
  measured for it on public applications beside its findings, and each finding quotes the rule it
  concerns. **Read the drawings** reads the matter's drawing papers when you ask, and the sheet checks
  then read the sheets in force, a replacement sheet taking the place of the sheet it replaces.
- **A replacement sheet for a drawing objection.** An item of the action objecting to the drawings
  offers Prepare a replacement sheet: choose a figure from the Figures tab, and the program lays out
  the sheet labelled "Replacement Sheet", carrying the sheet's other figures as filed, or a new sheet
  for an added figure. The reply in Word gains an Amendments to the Drawings section with each sheet's
  facts and the sheets attached, and Next steps asks for the sheet until it is prepared. **Try a sample
  with a drawing objection** opens application 17/095,189's own non-final rejection, which objects to
  its drawings, with its claims, specification and drawings as filed. In continuation work, a new
  figure can be briefed from the parent's specification and drawn on the Claims tab.
- **Figures on the command line.** `continuation-drafter figure` works on files: `figure brief` reads
  what each figure is to show from a specification, `figure draw` draws a figure from a confirmed
  brief into a folder, `figure redraw` redraws one from a page of a PDF or a picture, `figure check`
  measures folders' sheets again with no model, and `figure export` writes their sheets as a review
  copy, or without the notice once you record your review. A folder the command line wrote can be
  imported into a matter's Figures tab.

### Changed

- **Licence keys name the product they are for.** A key now carries the product it unlocks, its own
  identifier, an expiry and the signing key's name, and this program accepts only a key issued for it:
  a key for another product is refused with a message saying so. No licence key had been issued before
  this change, so no key anyone holds stops working.

### Fixed

- **A drawing paper you add is listed as Drawings.** The Papers tab offers Drawings as a kind of
  paper, and a paper the Office files as drawings is listed with the sorted papers under that name;
  the drawings are kept with the matter and are not read for the record unless you ask.
- **A paper whose kind is not yet chosen says so.** Its menu reads "Choose what this is" until you
  choose, where it could show the first kind on the list.
- **A cited figure's link says how its sheet was found.** It reads "Open FIG. n" where a sheet's
  label names the figure, "FIG. n (sheet inferred)" where the sheet is found from its lettered views or
  the figures either side of it, and "FIG. n (drawing sheets)" otherwise; its tooltip names the sheet
  it opens and how many drawing pages could not be read.
- **A figure list is read whole.** A citation such as "FIGS. 1, 2, and 3", "FIGS. 5 and 6A-6C" or
  "Figures 6, 14, 17, or 26" names every figure in it, in the citations and on the drawing sheets alike.
- **More drawing pages are read.** Pages a PDF stores in compressed form are read, and in the right
  order; a page drawn in many pieces is reported as not read, rather than read as a page with nothing
  on it.
- **Getting the cited references again reads their drawing sheets again** when an earlier version
  read them, from the copy already on this machine, so a matter started before this version opens a
  cited figure as a new matter would. Nothing is fetched for it.

## [0.13.0] - 2026-11-07

### Added

- **Find in the papers.** Ask in the conversation where the matter's papers discuss something, and the
  program searches the specification, the parent's claims, the file history's papers and the references
  in hand. The model writes the search terms from your question, and every passage shown is the paper's
  own words, with its page, or a reference's paragraph or column, and a line for every paper saying
  whether it was searched. A passage read by OCR, one holding a word such as "not" or "may", and one
  that appears in another paper too are each marked. A search term can hold a figure as the papers print
  it, such as `18%`, `6.5` or `50 mJ/cm2`, so a question about a numeric limitation can be searched. A long sentence is shown around the words found,
  with each cut end marked.
- **Digest the files.** Ask in the conversation for a digest, and the program reads every file of the
  matter (the specification, the file history's papers, and your own files) and shows statements of
  what each one states, each above the file's own words it rests on and a link to its page. Each
  statement's wording is a model's and passed a second model's reading, from another family of models
  than the one that wrote it; a passage carrying a word of determination or outcome is shown as its own
  words with no statement above it. Statements are grouped under the questions they answer, and can be
  read file by file, with what the reading did not reach. Mark a statement checked or flag it, start
  with a sample the program draws, and export the digest to Word. A digest runs on its own while you
  keep working, and nothing it wrote is shown until it has finished.
- **Your own files for a matter**, such as a client's notes or a declaration's exhibits, kept outside
  the file history and on this machine only: no reply feature reads them, and they are never sent to a
  remote model. A file's text that its pages do not show is noted, and a digest writes nothing about it.
- **Settings name the model for each step of a digest.** A digest runs on Ollama, LM Studio, or another
  OpenAI-compatible server on this machine. Its checking model must come from a different maker's base
  model than the model writing the statements: the program reads that from the family Ollama or LM
  Studio reports, and for a server that reports none, such as llama.cpp or vLLM, you state the maker in
  Settings. Each digest records which it used.
- **Third-party notices.** Each release publishes `THIRD_PARTY_NOTICES.md` beside this changelog, with
  the licence of every third-party component the program is built with, reproduced in full.

### Changed

- **The conversation checks the quotations in its answers.** A quotation found in none of the matter's
  papers, or only in the applicant's own, is named in a note under the answer.
- **The claims and the remarks of a response keep their pages** when the response is divided, so a
  passage of either is placed on its page.

### Fixed

- **A figure the examiner cites opens at its own drawing sheet on more references.** The program finds
  the drawing sheets of a reference's printed copy by the sheet numbers its publisher prints, so a sheet
  with dense drawing is read as a sheet, and it reads a sheet's label printed as "Fig-4", "FIGS. 7B-7G" or
  "FIGS. 3 and 4". Where no sheet carries the cited figure's label, it opens at the first drawing sheet.
- **Every drawing paper in a file history is read as drawings**, whichever kind of drawing Patent Center
  lists it as, and two drawing papers filed the same day are not named as the same paper added twice.
- **The reply and the conversation confirm a remote model before they send.** Drafting an item of
  the reply, reading an Office paper and sending a message in the conversation ask the same question
  the drafting buttons ask before a matter goes to a remote model, or to a local model whose address
  is another machine, which the question then names. You answer it once per session; a message you
  decline to send stays in the box, and a message you edit before answering is sent as edited.
- **Every page of an exported PDF carries the whole notice.** The maturity notice at the foot of each
  page is printed in full, over as many lines as it takes, inside the bottom margin and clear of the
  claims.
- **A quotation that turns a passage's sense is not found.** The quotation check accepts a long
  quotation a few characters off its source, as a scan's misreading. A quotation that changes, drops
  or adds a word such as "not", "cannot", "may", "must" or "if" now reads as not found, so Check my
  reply names a quotation saying "does include" where the paper says "does not include".

## [0.12.3] - 2026-11-05

### Fixed

- **Try the sample opens the Office Action already read.** The reply sample shows its rejections, and
  you can choose an approach for each, before any model is set up.

## [0.12.2] - 2026-11-05

### Changed

- **The scoring panel keeps each draft apart from its own model family.** A judge, or the adversarial
  support check, from the same family as the model that wrote a draft is not counted toward that draft,
  as the draft's own author already was not. A model whose family cannot be read from its name is named
  in the run's notes. Panel scores carry the rubric version `judge-rubric@1.3.0`, so drafts are compared
  with drafts scored under the same version.

### Fixed

- **An analysis that finds nothing says so.** When discovery, a straight-through draft or an analysis
  asked for in the conversation finds no additional supported direction, the run completes with "No
  additional supported direction was found in this analysis." and offers another reading. The
  directions you already keep stay as they are. On the command line, `draft` exits successfully with
  the same sentence in its notice.
- **The revision report says whether what is left was checked.** After a revision run that stops
  before the check finds nothing more to fix, the revised claims are checked again, and the findings
  that check reports are the ones shown. When that check does not finish, the revision is marked
  unchecked, including after you use it as the drafted claims.
- **A clean check of the claims clears the findings before it,** and marks the claims checked.
- **The limitation audit's findings are shown as suggestions.** They stay with the audit's turn in the
  conversation, so revising the claims works from the check's findings alone.
- **Every claim of a revision is held to the same checks.** When those checks hold back every rewrite
  in a revision pass, the full set is revised, and each of its claims goes through the same checks.
- **Claims numbered 100 and above are read from the record.** A claims paper with a large claim set,
  common in biotechnology and chemistry, shows every claim in the claims as filed, the pending claims
  and the timeline, and a claim's dependency on a claim numbered 100 or more is read.
- **A typed claims paper keeps names such as `NAD+`, `Na+` and `C#`.** The cleanup that removes what
  a scan makes of struck-through text runs on scanned papers only.
- **The claim timeline shows an amendment that changes a number.** A limitation whose range or value
  was amended, such as a temperature range narrowed between rounds, is placed in the round that recites
  its numbers. A claim reference, the claim's own number and an application number in a page header do
  not count.

## [0.12.1] - 2026-11-04

### Added

- **Import from Patent Center.** Drop the papers you downloaded from Patent Center, as a zip of separate
  files or as one PDF, for any number of applications. Each application's papers are shown together
  with the matter that holds that application, or a new matter with its client, and nothing is added
  until you choose. A paper Patent Center named is sorted by its document code; any other is read and
  sorted by its own words, for you to confirm on its matter's Papers.

### Changed

- **A Patent Center zip on Papers.** The several-papers drop on Papers, and the related application's
  file history, each take a zip of Patent Center papers as they take its single-file download. A file
  in the zip that is not a PDF, Word or text file is named rather than added.
- **A paper that does not fit its matter is pointed out.** A paper whose caption names another
  application, or one of a kind and date the matter already holds, is added with a note saying so, for
  you to keep or remove. A matter with no application number yet takes the one its paper names.
- **A quotation across a page break is checked past the page's header.** An Office action's running
  header and art unit are passed over when they fall between a quotation's words, on scanned papers and
  on papers with a text layer alike, including a header the scan misread.
- **A smaller download.** The built-in web interface is packed without the notes written for its
  maintainers, which makes each binary about 280 KB smaller, and source file locations are recorded
  relative to the project rather than to the machine that built it, so a release can be rebuilt to
  the same bytes.

### Fixed

- **An item's work stays with it when the action is read again.** When an Office action is read again
  and the new reading words an item's heading differently, its approach and drafted units move with it,
  matched by where the examiner's own sentence sits in the action. Work the program cannot place, such
  as work on two rejections a new reading takes as one, is listed under the items as work from an
  earlier reading, with the item it seems to belong to, for you to move or discard.
- **Papers for another application are offered a matter of their own.** A zip or download dropped on a
  matter whose papers all name another application leaves the matter's file history as it is, says
  which application they belong to, and offers to start a new matter for them through Import from
  Patent Center. Papers whose names give no application are added to the matter they were dropped on.
- **A number that is not the matter's application gets a warning first.** Getting a file history from
  the USPTO by a number other than the matter's says it may be a patent number, and offers a new matter
  for it or this one anyway.
- **Two papers of one kind filed on one day each keep their own text**, from a zip or from the USPTO.
- **A matter keeps its client** when a new specification is added.
- **A document larger than the program reads is refused by name**, wherever it is fetched or read.
- **The check for new papers names each matter it could not check**, with why, and runs only when it
  is turned on in Settings. The checks for an update and for new papers answer only the app's own page.
- **A paper's own application number is read from its running header**, and a parent's, a
  provisional's or a copending application's number in its text is not taken for it.
- **The note that no argument was found** names the rejection by its section as the action does,
  appears only when the drafter wrote no argument, and goes when you add one.
- **A cited foreign reference read from the file history** is the copy that carries the cited number as
  its own; a copy that could not be read is counted in what the note says.
- **Importing again after a failure** continues where it stopped, and a paper that could not be read is
  named.
- **A failure at the USPTO Open Data Portal** is answered with steps about the Portal and your key, and
  a key a model provider refused names that provider's key.
- **Figures in a scanned reference** are placed on its drawing sheets rather than on description pages
  that name them, and are found faster.
- **Smaller fixes:** a list of figures after a single figure, a lettered range of figures, a grant's
  figure discussion label, a priority date the USPTO gives labelled as the earliest foreign priority,
  and two files of one name in a zip.

## [0.12.0] - 2026-10-31

### Changed

- **The action's dates, in fewer words.** The action shows its mailing date, the first due date and
  the final deadline, each marked as an estimate, with one note: the program is not a docketing system,
  and the due date is yours to determine, including after any extension. How the dates were counted is
  one click away.
- **Matters by client.** Type a client for a matter, and the matter list groups matters by client, with
  each matter's Office actions beneath it. A click on an action opens it.
- **The claims page.** Before the response, the whole claim set: each independent claim with the
  examiner's citations against its limitations, and its dependent claims beneath it. Hover over or tab
  to a citation to read the examiner's own words.
- **Fold a dependent claim into the claim it depends from.** The amendment is written into your proposed
  claims at once, marked up as the claim listing marks it, with Undo, and the specification's passages
  that carry the folded words are shown. A claim left depending from a canceled claim is named in the
  check of the reply.
- **A dependent claim's citations.** The examiner's citations are laid out for a one-clause dependent
  claim ("The device of claim 1, wherein ...") too.
- **Get the file history from the USPTO.** With your Open Data Portal key, the Papers step gets a
  published application's file history and reads it as a Patent Center download is read; it sends the
  application number, with your key, and nothing else. A paper the Portal holds back for a moment is asked for again, so the
  whole history arrives. A setting, off unless you turn it on, checks each matter for new papers when
  the app opens.
- **Drafting from your amended claims.** Once your reply amends the claims, the drafter argues the
  claims as amended, so its arguments address the words you added.

## [0.11.1] - 2026-10-29

### Changed

- **Open the figure the examiner cited.** Beside a citation of a figure, and beside a cited paragraph
  that discusses one, "Open FIG. 5" opens the reference's printed copy at the drawing sheet that shows
  it. The printed copy is kept for every fetched or attached reference, and each sheet's figure labels
  are read on this computer.
- **The text around a citation is one click away.** The paragraphs before and after a cited one, and
  the description's discussion of a cited figure, are listed collapsed beside the citation, so the
  cited passage reads first.
- **An argument about an apparatus claim that rests on what the reference's part is for is flagged**,
  with MPEP 2114's rule on intended use beside it, so the difference argued can be checked against the
  structure the claim recites.

### Fixed

- **An examiner's acknowledgement of an election is shown with the claim statuses**, not listed as a
  requirement to address.
- **A figure the examiner embedded in the action is no longer read as a reference's name.** Office
  actions saved from the Office's word processor mark each embedded image with a line of text, which
  the program now recognizes as an image.

## [0.11.0] - 2026-10-27

### Changed

- **Draft again, avoiding what you dismissed.** Drafting an item again gives the drafter the units you
  dismissed for it, so it writes different ones; the dismissed units stay listed with Restore, and the
  button says how many it avoids.
- **More of the reference beside a statement that it lacks something.** When a drafted unit says a
  reference does not describe a claim's words, the passages shown with it are searched for the claim
  words the unit restates, and, for a rejection over a combination, the other references of the
  combination are searched too and shown as read because the rejection combines them.
- **A drafted unit that speaks of the text its drafter was given is flagged**, so a sentence telling the
  examiner what "the provided text" of a reference contains is shown for review before it is added.
- **Drafted arguments rest on what the references describe.** The drafter is asked for arguments that
  would still stand if the examiner cited more precisely or explained further, and writes fewer that only
  ask the examiner to explain.
- **A reference described in the claim's words is flagged.** A sentence that names a reference's
  element with the claim's own term, where the reference's text uses other words, is shown for review,
  so the reply can describe the reference in its own words beside the claim's.
- **A private note when no argument is drafted.** When the drafter finds no argument for an item, the
  item shows a note to you, never offered for the reply or any export, naming the claim's words compared
  and what the reference says of them, with a button to draft amendments for the item instead.
- **Read all of a reference for one item.** Beside a statement that a reference lacks something, you
  can have the item drafted again with the whole of that reference. Before it runs, the page says how
  much it will read for the selected model, and the drafted units say the drafter was given the whole
  reference; what you reviewed is still yours to confirm.
- **The text around a citation.** The citations panel shows, marked as context, the paragraphs just
  before and after a cited one that continue its discussion, and the description's discussion of a
  cited figure.
- **A reference not in hand says why, and can be uploaded where it is cited**, including one the action
  cites with no number, such as an article.
- **References from the USPTO Open Data Portal with your key.** Save a Portal key in Settings and a cited
  US reference Google Patents does not have is read from the Portal instead; a reference neither has
  names both sources tried.
- **A cited foreign reference read from the file history.** With a Portal key, a foreign patent document
  the action cites can be read from the copy filed in the application's own file history.
- **American spelling throughout the app.** Settings shows "License", the start screen reads "Draft a
  response to an Office Action", and drafted statements say claims "are canceled".

### Fixed

- **Current Claude models run through the Anthropic provider.** A model whose provider no longer
  accepts a sampling temperature is called with its default sampling, and the run's record says that
  its answers can differ from run to run.
- **`serve --provider` chooses where the interface's models run** for that session, as the provider
  setting does, and an unknown provider is refused when the server starts.

## [0.10.2] - 2026-10-22

### Changed

- **OpenAI's reasoning models through your own OpenAI key.** With `--provider openai`, the o1, o3
  and o4 models and the GPT-5 and GPT-6 models are sent without a temperature, which they accept only
  at its default, and the run's record says so, since their answers can then differ from run to run.
- **A key the provider does not accept is answered as one.** When a provider refuses the key, the
  command line and the web interface say to set the key, whatever words the refusal uses.
- **Updated components**: the OpenAI-compatible client library, the image decoder that reads scanned
  pages, and the web interface's Alpine.js, now 3.17.5.

## [0.10.1] - 2026-10-20

### Added

- **Embodiments are related to the parent's prosecution record.** With the parent's file history
  attached, each embodiment Embodiments finds carries one sentence on how it relates to the parent's
  prosecution: the limitations of the claims as allowed it builds on, each named with its claim and
  whether it was in the claims as filed or added in a round of prosecution, and the examiner's reasons
  for allowance, the notice of allowance read first when it has not been. Every claim, round and
  quotation the sentence names is checked against the record, and a sentence that does not check is
  not shown. The run says what of the record it read; give the claims as allowed as the parent claims
  to have their limitations placed.
- **Next steps for continuation claims.** On a continuation matter the rail lists what the matter has
  left, under the same headings as a reply's: discover or keep an embodiment, draft first claims,
  check the claims, review the findings not yet marked reviewed, and read the words a claim uses that
  the specification's text does not. The Claims tab shows how many claims there are and how many
  findings wait for review.
- **Every quotation with a PDF in hand opens at its page.** The specification and the references
  are kept as PDFs with the matter as well as the Office action: an attached reference, and a granted
  patent's printed copy when it is fetched by number. A drafted unit's quotation of the action, the
  specification, the claims or a reference, and an embodiment's passage on the Embodiments step,
  each offer *Open at its page*, a scanned paper read by OCR included, and a quotation that runs
  over a page break opens at the page it starts on. A specification dropped on the Embodiments step
  or attached in the conversation is read the same way as one added under Papers, and the step says
  it is reading it.
- **Changes since your download, for the claims.** Downloading the claims from the Claims step, as
  Text, Word or PDF, is recorded with the matter, and *Changes since your download* shows each claim
  that has changed since, word by word, as a reply's document view does. The command line's `export`
  writes plain text too (`--out claims.txt`).
- **A history of the claims.** *History of these claims*, under the claims, lists how they came to
  be what they are: drafted and by which model, revised, expanded into a full set, edited by hand, a
  revision used or undone. After every change to the claims, by any route, the numbers a claim uses
  that the specification's text does not state are checked again.
- **Keys on the embodiment and claim lists.** As on a reply's drafted units, j and k move between
  embodiments or claims; on the Embodiments step a keeps one just found and d dismisses one, and on
  the Claims step r marks a claim's next finding reviewed.
- **Notes on the claims.** A note can go on one claim or on the whole claim set, as on a reply, and
  is resolved rather than deleted. A note on a claim keeps the claim's opening words, so after a
  revision renumbers the set it says which claim it was written on. Notes are never written into
  any export.

- **An amendment you add to a reply goes into your proposed claims.** Each drafted amendment names
  the claim its words go into and shows them. Adding it to your draft writes those words into that
  claim, as its last element, so *Reply in Word*'s claim listing shows them underlined and the claim
  as currently amended; the claims are filled first with the claims in use, one element per line.
  Choosing to cancel claims marks them canceled the same way. Taking the unit out takes its words or
  the cancellation out exactly, and leaves anything you changed since. The proposed claims keep a
  history of each change, and *Changes to these claims since your export* shows them word by word.
  *Check my reply* reports an amendment in your draft whose words your proposed claims do not hold.

- **Reply in Word is laid out as a filed response.** It opens with a caption of the facts the Office
  action's own cover prints (application number, filing date, first named inventor, examiner, art
  unit, confirmation and docket numbers, and the title from your previous response when it is in
  hand), a title naming the rule the reply is filed under (37 CFR 1.111 after a non-final action;
  1.116 after a final one, or 1.114 with a request for continued examination), and lines saying where
  the claim listing and the remarks begin, as MPEP 714 recommends. Every page carries a running
  header, and the remarks end with a conclusion inviting a call and a signature block for you to
  sign. A fact the record does not hold, a page number, a signature or a fee authorization is a
  bracketed place to fill.
- **Choose what a reply to a final action is filed as.** Under *After a final action*, *This reply is
  filed as* records a reply under 37 CFR 1.116, a request for continued examination or an appeal; the
  reply's title follows it, and *Check my reply* reads your choice.
- **Replies to restriction requirements and Quayle actions** are drafted and saved like any other
  reply, and their Word file is titled for the paper they answer.

- **Two sample layouts, and your own.** *Layout*, beside *Reply in Word*, exports a reply in Sample A
  (the application's facts as labeled lines, titled with the rule it is filed under) or Sample B
  ("In re Application of", a mail stop and a salutation, titled Amendment), each composed from the
  parts most filed responses carry, and each downloadable as Word to adapt. A reply of yours uploaded
  as a template now gives its layout too: its caption's labels with this matter's facts in place of
  the ones it held, its title, salutation, conclusion and signature block, unsigned. A template that
  carries a claim listing, such as a paralegal's draft, adds its claims to the record, to choose as
  the claims in use.

- **The caption's title, from the papers that state it.** Reply in Word's caption gives the
  application's title as the papers in hand state it as of the action answered: the application data
  sheet, a notice of allowance (an examiner's amendment to the title included), or the bibliographic
  data sheet. *Matter facts* shows it, with a field to type or correct it, which is used over the
  papers'; with neither, the caption keeps a bracketed place for it.
- **Amendments to the specification, its title and its abstract.** Answering an objection to the
  specification, the title or the abstract with *Make the correction*, a drafted amendment names what it
  replaces, a numbered paragraph, the title or the abstract, and is drafted over that text as it
  stands. Its replacement text is edited on the unit, marked up against the original as you type, with
  the changes since your export shown. Added to the reply, Reply in Word carries it under "Amendments to
  the Specification", before the claims, as 37 CFR 1.121(b) lays out a replaced paragraph, with the
  abstract on its own sheet; the contents line says where the section begins, and the check sheet
  quotes the rule. A paragraph number the specification in hand does not hold is flagged.
- **A first action answered from the application.** On a reply matter, an application given as the
  specification, as a Word file, a PDF or text, supplies the claims under its claims heading ("What is
  claimed is:") as the claims in use, so a first action needs only the action and the application. A
  claims paper dated on or before the action, such as a preliminary amendment or a previous response,
  is used before them.
- **Claims the action names that the claims in use lack.** Once the action is read, Papers names any
  claim the action names that the claims in use do not hold, and asks for the claims paper the action
  examined, such as a preliminary amendment.
- **A notice of abandonment is shown where the deadline is.** When a file history holds the Office's
  Notice of Abandonment or the applicant's letter of express abandonment, the line above the steps
  names it, and the action it names carries it on the action step and in the action's report: the
  notice's own sentences, any petition or decision dated after it by its title, and the rules on
  revival quoted (37 CFR 1.135(a) and 1.137, and the 2026 rule on a petition filed more than a year
  after abandonment). A notice added on its own is read as a notice. The reply is still drafted, as a
  petition to revive is filed with it.
- **Dates against today.** Beside the deadline, the cost of filing a reply today: within the period,
  in which month of extension and at what fee, or past six months from the mailing; after a final
  action, whether today is within two months of it. The cost check uses today when no date is
  entered. Today is this computer's date, and each date keeps the warning that the program does not
  docket.
- **A continuation's parent, issued or abandoned.** On a continuation matter the line above the steps
  names the parent and gives its issue date from its Issue Notification, before or after today, and
  *Matter facts* its notice of allowance with three months from it (the notice's own words on the
  issue fee quoted), the issue fee paid, and any notice of abandonment, beside MPEP 211.01(b) on
  copendency.

### Changed

- **A quotation is checked as it was quoted.** When a model shortens the examiner's words with an
  ellipsis, each part is found in the paper, in the order quoted and within about a paragraph of the
  one before, and the page shows the paper's own words for each part joined by an ellipsis. A
  quotation is found across a page's running header and footer, through a character a model's copy
  damaged, and through a scan's misreading of a letter in a word; a word added, left out or put in
  place of another, and a different number, are shown as not found in the paper. The reading of a
  paper, a drafted reply and its check sheet, and the notes relating an embodiment to the prosecution
  record all check a quotation the same way.
- **Labels you verify read that way.** An embodiment's badge reads *Passage cited, [0045]*, the
  specification passage cited for it, for you to verify; a unit written from the record with no model
  reads *From the record*. Every response date is labeled estimated, with the note that it comes from
  the mailing date and response period entered or read from the action, to be verified against the
  Office action and your docket, which is the system of record; the dates for an extension of time
  read as what they would be if an extension is available and taken.
- **The conversation's first discovery pass** is named *Find what the specification discloses beyond
  the parent's claims*.
- **The network inventory says when each connection happens**, and lists installing OCR on a Mac
  through your own Homebrew, which happens only when you ask.
- **An embodiment stays a candidate.** Its own sentence on how it differs from the parent's claims is
  removed when it states a conclusion about the subject matter, and the embodiment says so.
- **The prosecution record the conversation reads** places where each limitation entered the record
  against the parent claims you give as allowed or issued, as the *Prosecution record* panel does;
  with none given, it reads the rounds and says that placing the limitations needs those claims.
- **Address the Rejections and Objections.** The step that works through an action's items is named as
  practitioners name it, with the action's date, and with requirements when the action states one.
- **A statement of absence names what was not found.** Before a drafted statement that a reference
  does not describe something is added, it names the claim's words the drafter did not find in the
  passages it was given, and asks you to confirm that against the rest of the reference.
- **Arguments on a section 103 rejection engage the combination.** Drafted arguments address the
  combination the examiner proposes as a whole, can accept part of the examiner's mapping for the sake
  of argument without conceding it, and argue teaching away or a modification that defeats a
  reference's purpose where the references' own words support it; a passage that lacks the claim's
  words is not a ground by itself. A section 102 rejection is answered on the single-reference
  standard. The rules each kind of argument answers to are quoted from cached copies of the MPEP.

- **The buttons that save a file read alike on every step.** Claims are saved as Text, Word or PDF,
  wherever they are shown: the Claims step, a revision, or claims drafted in the conversation. The
  reply step offers *Reply in Word* and *Report of the action in Word*.
- **Reply in Word saves your last edit first.** A download started just after typing waits for the
  reply to be saved, so the file and *Changes since your export* both hold the text as you left it.
- **Scanned claim listings are read claim by claim.** A page of a claim listing whose claim numbers
  a scan placed apart from their claims is read again as one column, so each claim keeps its number
  and none runs into the claim before it. What a scan makes of struck-through words, letters joined by
  hyphens that no Office action in the record uses, is left out of the claims, and so is a response's
  page furniture: the firm's name, the paper's title, the application's title as a header and a
  document classification label or page marker ("2/9") printed on every page. A claim number OCR
  read with a comma for its period ("4, (Canceled)") opens its own claim. Where a scan moved a
  listing's claim numbers or lost them, the claims are numbered in the order the listing gives them,
  and a claim number or status identifier the scan misread by a letter or a stroke ("1}." for 11,
  "(Origmal)") is read as the one it is. A listing that names each claim ("Claim 4 (Currently
  Amended):", "Claims 1-3 (Canceled)."), as some firms write it, is read, and a previous response
  written that way is divided into its claims and its remarks.
- **The local model guide gives `qwen3.8:27b`'s drafting time as measured on further
  specifications**: 2 to 19 minutes each, where it said 2 to 12, in `models` and in `docs/models.md`.
- **A drafted amendment that brings in a dependent claim's words says so.** It names the claim it
  incorporates, which the action has already examined, and does not present words the claim already
  recites as new.
- **A restriction requirement is always an item to answer.** When the reading quotes only the Office
  Action Summary's "subject to restriction" line, the requirement the action's body states is kept
  as the item, quoting the body.
- **A claim listing marks only what changed.** When an amendment adds an element, the claim's last
  word stays as it was and only its period is marked, in double brackets, before the added semicolon
  and element; within a changed stretch, the deleted words come before the added ones.
- **A drafted amendment that proposes words a claim already recites says so.** Adding it writes nothing
  into your proposed claims when the claim it names already recites them, and one proposing the words
  of another pending claim names that claim.
- **Adding an amendment says when its words could not go into the claims.** When the claim it names
  is not in your proposed claims with its words, the unit is added to your draft and you are told the
  words were not written into the claim.
- **The caption is complete on more actions.** The first named inventor is read from the Office
  Action Summary's applicant where the cover's scan left it out, and the examiner where the scan set
  a bar between the name and the art unit.
- **The statement of dependent claims names only claims the claims hold.** A dependency a scan
  misread to a claim that is not there ("claim 1044") is left out of it.
- **The statement of dependent claims reads for one claim.** "Claim 5 depends from claim 4 and includes
  every limitation of claim 4."
- **A reply started mid-prosecution lists each claim's status as you last typed it.** Starting from
  the latest Office action and your previous response, the claim listing gives an unchanged claim the
  status your previous listing typed: Original stays Original, and a claim amended or added earlier is
  Previously presented. A previous response is dated by the date beside its signature, a form's blank
  included, and a running header or footer repeated on its pages is kept out of the claims.
- **A Patent Center download brings its specification.** The download carries the application as
  filed, and when the matter has no specification yet it is read with the Office papers and used as
  the matter's specification: support for an amendment, the section 101 material and every quotation
  of the specification come from it, and a quotation opens at its page in the download. When the
  reading finishes it names the paper it took; a specification you add under Papers is kept.
- **Scanned pages are read several at a time**, as many as half the machine's cores and at most
  eight, and a download's papers are read together. On a 16-core Mac a Patent Center download is read
  in about a seventh of the time.
- **Uploads of up to 128 MB**, so any file Patent Center gives in one download, up to its own 100 MB
  limit, is accepted.
- **A file history downloaded in parts is one history.** Patent Center gives at most 100 MB in one
  download, so a long prosecution is downloaded in parts; each later part of the same application
  keeps the papers of the parts before it.
- **A quotation of a paper in a Patent Center download opens at its page.** Each paper read by OCR
  keeps where its pages begin.

## [0.10.0] - 2026-10-14

### Added

- **The papers you upload are kept with the matter, and a quotation opens at its page.** An Office
  action or other paper you add, and a Patent Center file history, is kept as a PDF in the matter's
  own folder beside its text, and goes with the matter when it is deleted. Each kept paper links its
  PDF from the record, and a drafted unit's quotation of the action opens the PDF at the page the
  quotation is on.
- **Notes on your reply.** Add a note to a section of the reply or to the whole of it, for yourself or
  a colleague; resolve it when it is dealt with and it is kept, folded under Resolved, with Reopen.
  Open notes are counted under the export buttons, on their section in the document view, and in Next
  steps. Notes are never written into the exported reply.

### Changed

- **Each item of an Office action is its own workspace.** Address the items lists every item with its
  state (no approach chosen, approach chosen, to review, in your draft, reviewed), filterable by state,
  and its counts of units pending, waiting on a review scope, added, edited, dismissed and withheld.
  An item opens in place with the examiner's statement and the action's own words for it, the
  examiner's citations for a prior-art rejection, the response approach, and its drafted units, each
  added to the reply (the one filled button), edited or dismissed there, and taken out or restored
  again. Each row leads with the statute and claims (*§ 103 · Claims 1-2, 4-5 and 7*), the references
  by name beneath, and the approach; the item's full heading opens with it, and the step's tab counts
  the items with text in your draft (*3 of 8*). Drafting an item again (*Draft the 5 pending units
  again*) replaces its pending units and keeps the ones you added. *Add the 3 record facts* names the facts it
  adds. A drafting request typed in the conversation files its units under the same items. Drafted
  units from matters saved before this version are moved onto their items when the matter opens.
- **Working one item at a time, and the reply as a document.** When the step has the width (in focus
  or on a large screen), Address the items shows the list beside the open item, and the rail shows how
  that item was matched to the previous action's. The reply can be read as a document, its section
  headings in bold with what the last check found for each, and compared with what you last exported.
  Each drafted unit keeps its history: drafted, and by which model, then each add, edit, dismissal and
  confirmation. A critique finding's words can be shown in its claim; the previous round's items sit
  side by side; a group of embodiments resting on one passage can be given your name for it. Settings
  offers a compact density, and *Focus on this step* folds the matter list and the rail away.
- **Embodiments say where their passage is, and a second discovery sits beside the first.** Each
  embodiment's badge reads *Passage located, [0045]* (or *Passage located* where the specification
  numbers no paragraphs). *Run discovery again* keeps the embodiments you kept and lists what it found
  beside them, to keep or dismiss each. Embodiments whose passages were located at the same paragraph
  are listed together under a line saying so. A dismissed embodiment stays with the matter, under
  *Dismissed*, with Restore.
- **Several papers of the record at once.** Under Papers, drop or choose several actions, responses,
  claims and notices together: each is read in turn, sorted by its own words, and listed for you to
  confirm its kind and date, with any it could not sort under *Not sorted*. Once a template is loaded
  it folds to one line saying what was found, with its forms, Replace and Remove a click away.
- **The prosecution record is grouped by round.** Each round opens at an Office action and holds the
  papers dated before the next; papers before the first action are their own group, as are papers
  with no date, such as claims pasted as text, and each paper says how it was read (text layer, OCR, partly read with the reason, or not read). Where each
  limitation of a parent's claims entered its record is shown on a continuation's Claims step.
- **The round comparison says how each pair was matched.** A strip above it counts the items by
  label (modified, maintained, new, withdrawn), *Changes only* folds the maintained ones, and each
  paired item says what it was matched by: its ground, and the claims and references the two items
  have in common.
- **Critique findings by weight.** A line above the claims counts the findings checked in the text,
  those for your review, and the notes. The program checks two things itself and marks them *Checked
  in the text*: a dependent claim naming a claim not before it in the set, and a gap or repeat in the
  claim numbers. Words not found in the specification's text are a *Note*, in the ordinary text
  colour rather than as a warning, saying which of them the
  record's other papers use. Each finding can be marked reviewed; the marks stay with the matter
  until the claims are critiqued again. On a continuation matter, Next steps also offers the next
  pass to run.
- **The check of your reply leads with its counts.** One row per kind, with done of total and how many
  are open: the items the action states
  with matching draft text detected, the quotations found in the sources in hand, the amended claims
  whose added words were all located in the specification's text, and the facts about the claims,
  the record and the sentences a rule bears on, each opening onto its details, which name items by their short titles. The Reply step and the
  conversation show the same check the same way, a check asked for in the conversation is answered
  with those counts, and the drafted statements of absence still waiting for confirmation are counted
  beside it. An argument set under its item's heading counts as answering that item when it names
  the item's references or ground, as the heading names its claims.
- **What each piece of text is, said in words.** Each drafted unit carries a badge with a word and a
  symbol: *Record fact* (written from the record with no model), *Suggested text* (drafted, not yet
  added) or *Review* (a check flagged it, or its review scope is not yet confirmed); each quotation is
  a *Source quote* with a chip naming the paper and, where the source numbers its text, the paragraph,
  claim or column. A cited passage's status is one short phrase wherever it is shown (*Found at
  [0026]*, *Approximate location*, *Figure citation, not reviewed*), with the longer reason a click
  away. Units are added with *Add to draft* and set aside with *Dismiss*; *Add the 3 record facts* adds
  an item's record facts at once, and never a drafted argument or amendment. A unit's evidence is
  grouped by source: its quotations, its checks, then each reference with what of it was read, each
  passage shortened to four lines with Show all. With a unit selected, j and k move between units and
  a, e, d and s add, edit, dismiss and open the evidence. Every unit and item
  button is named, for a screen reader or voice control, by the words it shows. Paper kinds are named
  from one table the matter carries.
- **The message box sits at the foot of the conversation and stays out of the way.** It no longer
  lies over the page as you scroll, is one line when empty (Esc folds it back to one line), and,
  with an item open under Address the items, says which item you are asking about; the question is
  read as being about that item.
- **Next steps on a matter are the matter's own.** On an open matter the rail lists what the matter
  has left, under headings saying what each blocks or is for: *Blocks adding text* (review scopes to
  confirm), *Before you rely on the date* (dates to confirm), *To do* (a paper to add, an action to
  read, items with no approach, quotations in your reply not found in the sources in hand, items your
  reply does not mention yet) and *To review* (units pending); each takes you to the step where it is
  done, and to the item it is about. When a request fails, its recovery steps show first. Whether OCR
  is available is on the model page, beside the local models installed and which providers have a
  key.
- **A line above the steps says what the matter is.** On every step: the application number (read
  from the action's cover sheet when no bookmark names it), the latest action and its date, the
  computed deadline, with a chip when its mailing date is not confirmed, the claims in use, and where
  the model runs, with the deadline's warning beneath; dates on screen read *September 1, 2020*, and
  the model's chip says *Local* or *Remote*. Matter facts open from it: the deadline with what
  it was counted from and what that date rests on (Patent Center's bookmark, a date read from the
  paper and not yet confirmed, or one you confirmed), the earliest date the application claims, the
  claims paper in use, with a warning when it carries no date, and the matter's cost so far. The
  deadline says the period for reply it was counted with, as read from the action. The
  deadline on The action and in the exported report says what its mailing date rests on too.
- **A response approach is chosen for each item before it is drafted.** Each item offers its own:
  arguments, amendments, both, or canceling the claims for a rejection; for a nonstatutory double
  patenting rejection also a terminal disclaimer, written as a statement over the patent the action
  names with the section's closing request kept; for a statutory one no terminal disclaimer, with
  MPEP 804.02 quoted beside the list; for an objection, the correction or an argument; for a
  restriction, an election with or without traverse. Every list ends with Other, in your own words,
  which the drafter is given as you wrote them. One click gives arguments and amendments to every item
  without an approach. An item with no approach is not drafted, and a drafting request typed in the
  conversation says which items were left without one.
- **A statement of what a reference does not describe shows what it rests on, and is added only once
  you say what you reviewed.** Beside such a unit are the reference's passages the examiner cited for
  the item and its passages closest to the claim, with a note that the rest of it was not read here.
  *Confirm review scope* asks what you reviewed: the passages the examiner cited, the passages shown,
  or the whole of each reference; the answer is kept with the unit, and short of the whole, *Draft this
  item again about the passages read* drafts the item saying what the passages read do not describe.
  The drafter marks which references each unit is about; a unit it did not mark is still held to the
  confirmation when its wording reads as one, and says which applied.
- **Each critique finding names its kind, the claim's words and a suggested change.** A finding is
  labeled as a possible issue of a kind (antecedent basis, form, support and the others the
  critique checks), with the claim's own words it is about and the change it suggests, and a
  weight saying where it came from: *Checked in the text* when the program confirmed it from the
  claims with no model, *For your review* otherwise. An antecedent-basis finding is checked against
  the claim and the claims it depends from: where they introduce the term, the finding is not shown
  and the count of such findings is stated; where they introduce it within a longer phrase (*a
  temperature-actuated valve assembly* for *the valve assembly*), and where a non-limiting-preamble
  finding quotes words after the claim's transition, the finding is set aside with one line saying what
  the critique said and what the claim's text holds; where nothing introduces the term, the finding is
  marked checked. Findings set aside are not given to the revise passes. In a check of your reply, a
  finding also in the last check says so, and *Dismiss this check* sets one aside with Restore. The best-practices review's set-level findings now reach the page.

## [0.9.0] - 2026-10-13

### Added

- **Address the items.** A reply's steps include one per Office action's items: for each, choose
  arguments, amendments or both, and draft it on its own; an amendment's reach into the claims that
  depend on it is stated beside the item. Each cited reference shows its publication, filing and
  priority dates as its source gives them, beside the earliest date the application claims, read
  from the specification's cross-reference, the filing receipt, the application data sheet or the
  bibliographic data sheet; where every date given is after that date, in an application examined
  under the first-inventor-to-file provisions, that is stated as a fact about the dates, with 35
  U.S.C. 102(a) quoted. Whether a reference is prior art stays yours to decide.
- **The previous round, compared.** When the matter holds the action before, each item of the
  latest action is labeled maintained, modified or new against it, with what changed (claims named
  or no longer named, references cited or no longer cited), and each earlier item it no longer
  states is labeled withdrawn, beside the action's own statement of the withdrawal and the sentences
  of its Response to Arguments that name the item. The labels also show on Address the items.
- **Decisions carried into each draft.** Under any message of yours in a matter's conversation,
  *Keep for every draft* keeps it as an instruction that every later draft of that matter's claims
  or reply follows, after any instruction you type, until you remove it. The conversation also
  knows which step you asked from, so a request reads in the context of the step on screen.
- **A reply of yours as a template.** Add one of your filed replies under Papers, and each drafted
  section opens and closes in its form, with the action's claims, ground and references written
  in. Only the form is used: a sentence of the template copied into a drafted point is removed.
- **Continuation claims in stages.** Embodiments lists what the specification discloses beyond the
  parent's claims, each saying how it differs from them, or that it only narrows a parent claim.
  Draft one independent claim and two dependents toward the one you choose; edit them in place or
  revise them with an instruction of your own; then expand them into a full set of the size and
  claim types you choose, with the types the specification describes offered, keeping your reviewed
  claims first and as you left them. Each drafted claim says which embodiment it was drafted toward
  and, when it keeps every limitation of a parent claim and adds to it, that by its words it narrows
  that claim; words the specification's text does not use are listed beside it.

- **A matter starts from what you are working on**: a reply to an Office action, or claims for a
  continuation application, each with a sample. A reply runs in steps (Papers, The action,
  Address the items, The reply) and continuation claims in theirs (Papers, Embodiments, Claims), and
  the conversation sits below every step.
- **The action, summarized.** For each Office action: whether it is final, the response deadline
  computed from the mailing date, with each month of extension and the six-month date, and the
  warning to check every date against your docket, which is the system of record; each item the
  action states, grouped by what the examiner applied (§ 101, § 103, § 112 by subsection, double
  patenting, objections, requirements, allowed or allowable claims) and attributed to the action;
  and a table of the claims the action examined, what each depends from, and every item stated
  against it. The report of the action carries the same.

- **Each paper is added on its own.** An Office action, the previous response, the current claims,
  the specification and a cited reference each go in their own slot under Papers, as a PDF, a Word
  file or text, scanned or not. A paper's kind and date are read from its own words (an action's
  from its cover sheet, a response's from its signature), shown for you to confirm or correct, and
  a response is read as its claim listing and its remarks. A complete Patent Center download still
  goes in whole, and keeps the papers you added.
- **Papers says what the work needs and which claims it reads**: the papers still missing for the
  matter's task, and the claims in use, with a choice of another claims paper for the reply.
- **A whole application is read at its claims heading**, on the command line (`draft --document`)
  and in the app alike: the claims below "What is claimed is:" or "CLAIMS" are the parent claims.

### Fixed

- **Each month of extension runs to the day matching the mailing date** (MPEP 710.01(a)), for
  actions mailed late in a month too: after an action of November 30, a month of extension runs
  to March 30.
- **Statutory and nonstatutory double patenting are kept apart** in the claim table, and a double
  patenting ground is worded as one.

- **Work done while the app answers a question stays in place.** Claims you adopt, a
  specification you edit, references fetched and reply drafts saved while a request is running
  are kept when it finishes, and a file history being read keeps the readings made meanwhile.
- **Attaching a new application keeps everything you supplied about the matter**: its parent
  claims, file histories, references, draft replies, spending and chosen model.
- **"Use these claims" opens them on the Claims step.**
- **Each requirement is headed by what it requires**: a restriction as a Restriction
  Requirement, and a requirement for information as a Requirement for Information, with drafting
  guidance for answering it.
- **Claims you change are marked unchecked** until a critique reads them.
- **Every check of a reply reads which claims depend from which the same way.**
- **A Word document's struck-through text is read as deleted**, so a claim listing's deletions
  are not read back into the claims.
- **A reference found under a different kind code from the one cited says so** beside the
  citation.

## [0.8.0] - 2026-10-12

### Added

- **The window your OpenAI-compatible server holds a model at is known before anything is
  sent.** The tool reads what llama.cpp, vLLM and LM Studio declare, or uses the window you
  state (`CD_LOCAL_OPENAI_CONTEXT_TOKENS`, or Settings, for one model), says which before the
  first call, and sends only calls that fit. A server that declares nothing is measured, with
  prompts that carry nothing of your specification, and when nothing can say the window the run
  tells you where your server shows it.
- **`models` and the model picker show what your OpenAI-compatible server declares**: each
  model's window and where the server states it, or what a run does when it does not. An Ollama
  address given there is recognized as Ollama. Nothing is sent to find out.
- **The memory a larger window needs is worked out before a model on Ollama is loaded at it**,
  counting each request your server runs at once. A window this machine cannot hold is declined
  before anything is sent, and a tight fit is pointed out.
- **The end of a run reports what each model server held each model at**: the window, who chose
  it, how many requests at once it holds it for, any reload from outside the run, and any part of
  the model held outside GPU memory. `models` and the picker report the same for a model loaded
  now.
- **Scores from a model server on your machine come with guidance for scoring like for like.**
  Measured: one judge model scored a claim set differently after the server had judged another
  claim set than on a freshly loaded model, ten times out of ten, with or without the server's
  prompt cache; another model gave the same verdict both ways. `judge`, `panel`, `compare` and
  the web app's scoring say so, and say how to score drafts on equal terms: each on a freshly
  loaded model.
- **Settings has a field for how many requests your model server runs at once.**

### Security

- **A model your Ollama server forwards to another machine is identified and not used.** Ollama
  can list a cloud model beside the ones it runs and send each request for it on to another host,
  while the address this tool dials is still your machine. The tool asks Ollama where it runs a
  model before sending to it, declines one it forwards and names the host, and sends only to a
  server that can say where it runs the model. The model list marks such a model and does not
  offer it, and `models` names it.

### Changed

- **An Ollama server given as the OpenAI-compatible local provider runs on Ollama's own API**,
  which sets the context window on every call. The run says so.
- **A panel at a remote provider runs three calls at once**, as a reply's items do. On a model
  server you run it goes model by model, so each model loads once, as many calls at a time as the
  server runs: the figure in Settings, else the one llama.cpp or LM Studio declares, else one.
  `CD_CONCURRENCY` overrides both.
- **A local model reached as an OpenAI-compatible server gets the local per-call deadline** of
  20 minutes, matching the advice after a timeout.
- **A draft keeps its claims when the best-practices review does not finish**, on the command line
  and in the web app alike, and says the review did not complete and why.

### Fixed

- **A run through your own OpenAI-compatible server works end to end**, measured through
  llama.cpp, vLLM and LM Studio. Each structured step is sent its JSON schema, which LM Studio
  requires and vLLM uses to keep a small model's JSON well formed; a model is asked not to think,
  as on Ollama, and any deliberation a server returns is kept out of the answer; an answer that
  runs out of room is retried at a size the window admits; and every request carries its length
  limit in the form each server reads.
- **Each run in the web app asks your model server for the window that run needs**, so a long
  specification sizes its own run and the next run sizes its own. What the server says about a
  model, its version and how many requests it runs at once are read for each run too, so a model
  pulled again or a server that updated itself is seen.
- **A prompt an OpenAI-compatible server cut is caught.** A local server such as LM Studio or
  llama.cpp chooses its own context window, and some cut a longer prompt without saying so. The
  tool checks what the server reports reading against what it sent, on every OpenAI-compatible
  server as on Ollama, and a run that finds its prompts were cut stops and saves nothing, keeping
  what the matter held.
- **A server's "prompt too long" answer is named for what it is**, with the window the server
  holds the model at when it says, and how to raise it.
- **A check that read only part of the specification says so.** When the final critique, the
  best-practices review or a panel member was refused or cut by a smaller window, the draft
  stands and the result says which check fell short and why.
- **The picker's tab for your own OpenAI-compatible server lists your server's models without a
  key**, and describes them as running on this machine.
- **`models` names a model on your own server as local** when its name has a slash, as vLLM, MLX
  and LM Studio name models, and `models --json` carries the machine report.
- **Two prompts a server you run cut to the same length are caught, including when its prompt
  cache served part of one.**
- **A prompt cut to half the window on Ollama's own API is caught**, including when it is only a
  little longer than the window.
- **`bench --calls 8` runs eight calls at once**, as the advice recommends.

## [0.7.5] - 2026-10-10

### Security

- **Built with Go 1.27, which fixes nine security advisories in the standard library's networking
  and TLS code.** Go 1.27 is the supported line, so updating brings these fixes.

### Changed

- **macOS 13 Ventura or later is required**, and the previous releases run on macOS 12 or later.
  On an older Mac the updater does not install this
  version, and the one you have keeps working.
- **On macOS and Windows, `SSL_CERT_FILE` and `SSL_CERT_DIR`, when set, now decide which
  certificate authorities are trusted** for connections to model providers and patent sources,
  instead of the system's store. Most machines set neither.

## [0.7.4] - 2026-10-08

### Fixed

- **Drafting no longer writes a software claim for an invention with no software in it.** The
  drafting instructions were written around computer-implemented examples, and on a mechanical
  specification that discloses no software a draft could include a computer-readable-medium claim
  the specification does not support. A claim in a second statutory class is now proposed only in a
  form the specification describes, in any technical field.
- **The critique reports each defect as the kind it is.** It showed the model a sample defect, and
  smaller local models reported what they found in the sample's words, so subject matter the
  specification lacks came back as a missing antecedent.
- **Advice after a timeout gives the right numbers.** The suggested setting is worked out from the
  limit that stopped the run, and the per-call default is stated for local and remote models
  separately: it said 20 minutes for both, and a remote model's is 12.
- **Advice after a timeout names the limit that stopped the run and the command that was run.** A
  run stopped by `--timeout` was told to set `CD_RUN_TIMEOUT_SECONDS`, which does not move a deadline
  given on the command line; it now suggests a longer `--timeout`. The suggested command is the one
  you ran rather than always `draft`, `--timeout` is offered only to commands that take it, and the
  step about cutting the specification down is left out when the specification is small enough to
  be read whole. A run's deadline that fired during a model call is no longer reported as that
  call's own timeout, and is no longer retried.
- **A model that repeats itself until it reaches the output cap is stopped and reported**, rather
  than given a larger cap, which a looping model only fills with more of the same. The error says the model
  was repeating itself and suggests a different model.
- **A criterion score outside its range no longer moves a claim's score.** Each score a judge gives
  is held to that criterion's range, so a judge answering out of range can no longer score a claim
  above 100.
- **Advice after a cut-off answer suggests a larger output cap than the default**; it suggested the
  default itself.
- **Advice to switch models no longer names a particular model.** It points to
  `continuation-drafter models`, which names the measured local model that fits this machine, or asks
  for a model your remote provider offers.
- **A specification in Japanese, Greek or another script whose characters take more than one byte is
  no longer refused as unreadable.**
- **A scoring panel's time limit grows with the panel**, counting its rounds, its models and the
  adversary, instead of allowing for three model calls whatever its size.
- **The drafted reply to a section 101 rejection can quote the specification paragraphs shown with
  it.** Its drafting instruction said the material held no guidance while the material held both the
  guidance and those paragraphs.
- **The model picker's "Fits" label uses the same memory allowance as the recommendation.**
- **The cost of a late reply knows every day the Office was closed.** Its list of closures held only
  executive orders and days of mourning, so a reply period ending on a day the Office closed for
  weather, or on December 24 or 26, 2025, rolled over to the wrong day. Every whole-day closure the
  Office lists since 2018 is now counted.
- **A filed claim that refers to another claim reads as dependent wherever it is counted**, including
  one that names the other claim after its first limitation or after a status line. The excess-claims
  count and the reply's other checks had read some of these as independent, while the proofread read
  them as dependent.
- **Every Anthropic model is listed in the model picker**, not only the first page of the catalog.
- **A long quotation in a drafted reply is checked against its source.** Quotations of up to 1,400
  characters are looked for in the record, the specification and the references in hand; above 600
  characters they were passed over without a check. Their length is counted in characters, so a
  quotation with curly quotes or dashes is no longer measured as longer than it reads.

### Changed

- **The section 101 material looks for the evidence your argument needs.** Beside a section 101
  rejection it showed the specification's paragraphs that describe an improvement, which is what a
  software reply argues from. A claim that diagnoses or treats a patient is now read for paragraphs on
  the treatment and its clinical result (MPEP 2106.04(d)(2)), and a composition or other product of
  nature for paragraphs on how it differs from what occurs in nature (MPEP 2106.04(c)), each with that
  guidance quoted and a line saying which evidence was looked for and why.
- **Suggested requests in the conversation refer to your matter**, its claims and its targets,
  rather than to an example invention, and read the same whatever the technical field.
- **The judge's criteria are worded for every field.** Eligibility names each judicial exception
  (an abstract idea, a law of nature, a natural phenomenon) rather than a software-shaped "technical
  effect", enablement depth and the mechanism question name structures, compositions, steps and
  conditions, and a support quotation's location is asked for as the specification marks it. Each
  score is labeled with its rubric version, `judge-rubric@1.2.0`, so drafts are compared with
  drafts scored under the same version.
- **A panel report gives each draft one score.** The panel's score across the dimensions it assesses
  was also printed as a support score anchored to 35 U.S.C. 112(a); it is reported once, as the
  draft's aggregate, and the support section holds the support holes the adversarial reader found.
- **One number of revise passes everywhere, set in Settings.** The command line revised three times
  by default, the revise button once and the Draft tab not at all; each now runs the count saved under
  Settings, Drafting, which is 1 until changed. `--revise-loops` still sets it for one command-line run.

## [0.7.3] - 2026-10-08

### Fixed

- **The Prosecution record list shows every paper.** On a file history whose papers carry no page
  numbers, two papers with the same title (such as the examiner's lists of references) left the
  list empty while its count said how many papers there were, and the browser logged an error.
- **Each Office action has its own reply.** The draft reply and proposed claims were one per
  matter and shown under every action, so a unit adopted for one action appeared under all of them,
  and the reply exported for one action could carry another's text. Each action now keeps its own
  reply, its own checks and its own export, named for the application and the action ("18541216
  reply to non-final 2024-07-08.docx"). A reply written before this version is moved to the action
  its drafted reply answered.
- **Adopting a drafted unit no longer erases what you had typed.** The reply saves as you type,
  says when it is saved, and the browser asks before you leave while a save is still going.
- **Escape no longer leaves Settings while you are typing in a field**, which threw away what you
  had typed, and closing the menu with Escape no longer leaves the page.
- **Clear asks for a second click**, says what it will clear, and sits apart from the run buttons.
  One click erased the specification and the drafted claims.
- **Stopping a run keeps the claims you had.** A run stopped while it was checking its claims put
  them on the matter as unchecked, in place of the checked claims from the run before. The claims on
  screen now stay, dimmed, until a run finishes.
- **The web interface works with no network access.** It loaded the Alpine.js library from a
  public CDN when the page opened; the library is now part of the program, and the page makes no
  request to any other site.
- **The "added during prosecution" labels are readable in the dark theme.**
- **A run survives reloading the page.** Reloading during a draft or a reply in the conversation
  picks the run up again instead of losing it, and a run that finishes while the tab is in the
  background says so in the tab's title.
- **Ctrl+Enter works on Windows and Linux** wherever Cmd+Enter does, and on the Draft tab it runs
  the main button's action, the same as clicking it.
- **When Ollama is not answering, the models page and the Draft tab say so first**, with what to do
  and where to set its address, and no longer offer to download models it cannot see.
- **A matter in the trash opened by its address says it is in the trash** and offers Restore,
  instead of opening as if it were live.
- **An attached application keeps its file name** after the matter is reopened.
- **Nothing on the page jumps while a matter loads.**
- **Check my reply reads the claims you propose.** The amended-claim checks read status identifiers
  from the remarks, so with the claims in their own box they never ran. They read the claims box now,
  with each claim's status as the listing decides it, so a claim you change without typing an
  identifier is checked as amended, and the amended claims missing a statement of support or of
  distinction are named in one line instead of one line each.
- **Check my reply no longer counts a prior-art rejection as answered unless the draft names one of
  its references and one of its claims.** A sentence naming claim 1 and "103" counted as answering
  every 103 rejection of claim 1. The check now also reads "double-patenting" and "double patenting"
  alike, a reference misspelled by one letter, and the dependent claims answered as a class where the
  draft answers the claim they depend from.
- **The "prior art" and "the invention" flags read only your own words.** They no longer flag the
  words of a quotation, a rule restated after its citation, statutory language, a transcript, a
  denial ("is not prior art"), the standard legal tests ("the scope and content of the prior art") or
  the art the examiner cited ("the prior art rejection").
- **The official notice flag appears only when the action took official notice**, and a reply under
  37 CFR 1.116 or the After Final Consideration Pilot is told that the rejected claims remain open
  unless the amendment is entered, rather than that it mentions no request for continued examination.
  A reply that names a request for continued examination is not flagged.
- **A sentence bearing on several items is reported once**, naming each.
- **A quotation found only in your own papers in the record says so** and is not counted as found:
  a quotation repeated from reply to reply was found in the previous reply and reported as verified.
  A bracketed alteration of a phrase and a footnote marker glued to a word no longer make a quotation
  read as not found.
- **The claim listing gives the status you would file more often.** Two claims papers filed on the
  same day are read in the order they were filed, a record that begins with a later paper is no longer
  taken for the claims as filed (which marked unchanged claims Original instead of Previously
  presented), and a page's running header or two claims printed on one line no longer read as part
  of a claim.
- **The claim listing gives every pending claim a status.** A claim left out of your proposed claims
  was listed as unchanged; it is listed as not in the proposed claims and the check names it. A
  canceled range ("1-20. (Canceled)") cancels each claim in it, and a claim number followed by a
  comma, a scan's running header, and the characters a scan confuses no longer make an unchanged
  claim read as amended.
- **Reading an Office action that states two kinds of requirement no longer fails.** A restriction
  stating both a restriction and an election of species, where the reading listed neither, stopped
  the reading.
- **The references an action names are read whole and one at a time.** A reference followed by the
  next sentence where the action's full stop is missing carried that sentence in its name, two
  references joined by some of the ways examiners combine them were read as one, and a reference with
  "and" or a semicolon inside its own brackets was cut in two. A file history loaded before this
  version keeps the reading it stored.
- **Papers are named the way the record names them**: "final Office action of 2022-06-02" in an
  exported reply's title, a quotation's place and the checks, where the program's own label for the
  kind of paper ("office action final") was shown.
- **A heading for one claim says "Claim 12"**, not "Claims 12", in the record view, the checks and the
  exports.
- **"Draft a reply to the 101 rejection" drafts that item.** A request naming 101 or 112 drafted
  every item of the action; only 102 and 103 narrowed it.
- **Show in draft finds a finding about the claims in the claims box**, going to the claim it names
  or saying the claim is not among the proposed claims; it searched the remarks alone and said the
  text was gone.
- **A file history's papers are named for what they are.** An amendment filed with a request for
  continued examination counted the request twice, a supplemental amendment after a final rejection
  was read as a final rejection, and a request for a corrected notice of allowance as a notice of
  allowance.
- **A claim range a scan prints with two dashes, and an objection written without "are"**
  ("Claims 2, 8, 17, and 20 objected to as being dependent upon a rejected base claim"), are read.
- **Two more forms of claim listing are read**: "(Previously Cancelled)" as canceled, and "(Currently
  Amended - Withdrawn)" as withdrawn rather than amended.
- **A quotation found in a paper of the record no longer carries a paragraph number from that paper.**
  A remarks paper citing "[0049]" before the quoted words had its quotation placed at [0049].
- **Fees the USPTO schedule qualifies** ("less any amount previously paid") are read; they had been
  missing.

### Added

- **Download a reply from the chat**: a drafted reply in the conversation has its own export
  button, the same export as the one under the action.
- **Restore a drafted unit after adopting or discarding it.** Restore takes an adopted unit's text
  back out of your reply exactly as it went in, and says so if you have since changed that text in
  your reply rather than guessing what to remove. After each action the next unit is ready to act
  on, a count shows how many units you have adopted, and screen readers hear what happened.
- **Adopt the edit shows what your edit changes** against the drafted text before it goes in.
- **Check my reply leads with a one-line summary** and lists its findings by the kind of fact they
  state: the items the action states, quotations, the claims, the record, and sentences a rule
  bears on. Each finding says whether it is new or still there since you last checked this reply,
  findings that went away are listed, each rule is on its own line, a finding about a sentence can
  be shown in your draft, and you can mark a finding not useful (the mark is kept with the reply
  and hides nothing). Items you asked to leave out of a drafted reply are no longer counted as
  missing.
- **A quotation found in its source says where**: which paper of the record, or which paragraph of
  the specification, with the passage around it one click away.
- **Try the sample**: with no matters yet, one click opens a matter holding the short published-style
  application the walkthrough uses, with its filed claims, so a first run needs nothing from you.
- **A skip link**, and headings for each paper of the record and each item it states, so a screen
  reader can move between them; buttons repeated under each action name the action and its date.
- **After a final action, the paths the rules provide**, in the order of the rules, each with its
  fee for your entity size at the dated USPTO fee schedule, how many requests for continued
  examination the record already holds, and, for each proposed amendment, the words it adds that no
  claim the action examined holds. Which path to take is yours; the panel lists them.
- **Entity size in Settings** (large, small or micro), which every fee the program shows is given
  for. Until you set it, fees are shown for a large entity, and the after-final panel says so.
- **Section 101 material** under each section 101 rejection in the record view: the action's own
  sentences for each step of the analysis, the paragraphs of the specification that describe an
  improvement, and the USPTO guidance, quoted. The same material reaches the reply drafter for that
  item.
- **Check my reply names a term the proposed claims write two ways** ("document clip" and
  "documentclips"), for the claims an amendment touches.
- **The words each amendment adds, and where the specification holds them**: for each claim you amend
  or add, the words it adds, how many of them the paragraphs your remarks cite hold, and where the
  specification holds the others. Counts and places, never a finding that a paragraph supports the
  amendment.
- **The exported reply carries a support table and a quotation appendix**, each on its own sheet to
  adopt or delete: the paragraphs holding the most of each amendment's new language, and every
  quotation of four words or more with where it was found, the ones not found first.
- **What filing a reply on a date costs**: enter a date under an action's period and see the extension
  month it falls in with its fee, and the days counted against patent term adjustment, with the rules
  quoted. It is arithmetic for the date you enter and never a deadline; your docket is the system of
  record.
- **Restriction requirements**: the groups as the action states them, its sentences about linking
  claims, and an election statement with its blanks for you to complete. The limitations an action
  reads under 35 U.S.C. 112(f) are listed under it, Check my reply states facts about withdrawn claims
  for rejoinder, and names a placeholder term an amendment adds ("module configured to").
- **Interview agenda**: every item the action states, in its words, with the claims, the references
  and the language your proposed amendments add, to paste into the Applicant Initiated Interview
  Request and delete from. When a draft says an interview took place, Check my reply names the items
  of a complete record of its substance (MPEP 713.04) its sentences about the interview do not
  identify.
- **References of record and an IDS**: the patent documents the examiner and the applicant cited,
  read from the file history, the count against the size-fee tiers, and which paragraph of 37 CFR
  1.97 an IDS filed on a date you enter falls under. Attach a related application's file history to
  list the documents of record there and not here; only its reference papers are read and kept.
- **Excess-claims fees** for the proposed claims, counted against the most claims the record's papers
  presented, with the note that a fee paid on a count the papers do not show is not known.
- **Report of the action (.docx)**: the action's kind and date, each item in the examiner's words with
  the claims it affects, the period as the action states it, and after a final action the paths with
  their fees, for you to send to a client or adapt. It says nothing about what the action means or
  what to do.
- **Official notice in the record view**: each official notice an action takes, in its words, with
  MPEP 2144.03 quoted.
- **A drafted reply in the shape practitioners file**: each item of the action comes with a heading
  ("Rejection of Claims 1-20 under 35 U.S.C. 101"), an opening statement ("In the final Office Action
  of June 2, 2022, claims 1-20 were rejected under 35 U.S.C. 101.") and, for a rejection or an
  objection, a closing request that it be withdrawn, each written from the action and adopted, edited
  or discarded like any drafted text. Adopted, the opening goes first under its heading and the request
  last, in whatever order you adopt them, and the exported reply sets the headings in bold. A heading or
  an opening statement alone does not count as answering an item.
- **The claim listing one element per line**, in the app and in the exported reply: the preamble, each
  element, and each list of sub-elements indented by tabs, as a listing is typed.
- **The Office Action Summary against the action**: where the form's claim fields and the action's
  statements disagree (a claim listed as rejected that no rejection names, a claim rejected that the
  form does not list), the record view and the report of the action say so, with the form's line
  quoted.
- **Check my reply reminds you of the signature and date**: when the draft carries no signature in the
  /Name/ form, or is dated before the action or after today.
- **Check my reply compares the remarks with the claims you typed**: where the remarks say a claim
  is amended, canceled or new and the status you typed for it in your proposed claims says otherwise
  ("the remarks say claim 3 is amended, and the proposed claims give claim 3 (Previously
  presented)"). Only claims typed with a status identifier are compared.
- **Declarations and appeal briefs in a draft**: Check my reply names the statement and warning 37 CFR
  1.68 requires, or the claims, when a declaration's text lacks them, says what 37 CFR 1.116(e) asks
  of evidence after a final action, and names the sections 37 CFR 41.37(c)(1) requires that no
  heading of an appeal brief names.

### Changed

- **What the examiner said leads with the action you asked about**, open, with every other paper
  one line each that shows the date of the reply the record holds after it.
- **The right-hand panel scrolls on its own**, so it stays beside the work instead of making the
  page tens of thousands of pixels tall, and each paper in the prosecution record links to its
  reading.
- **The examiner's citations are a table**: the limitation, where the examiner cited it, and the
  reference's own words there, all at the same weight, with a control to hide it again. The claims
  paper is named by its date rather than its file name.
- **Find support lists the passage carrying most of the limitation's words first**, says how many
  of them each passage carries, marks them, and no longer breaks a passage at "e.g.".
- **Buttons say when they are working**, and when the program does not answer, the message says
  nothing was sent or saved.
- **The conversation keeps the start of a long answer on screen** rather than scrolling it away,
  and a control you tab to is never hidden behind the message box.
- **Rename a matter in place** in the matter list; the browser's pop-up is gone, the list's icons
  are larger targets, and deleting a matter for good asks for a second click on the page.
- **The More menu is a plain list of buttons** that Tab moves through and Escape closes.
- **Settings save as you change them**, the search services too, and say so; each checkbox sits
  beside its label.
- **The theme follows your system's light or dark setting** as it changes, until you choose one.
- **The directions are listed once** on the Draft tab, under the button that drafts them; the
  side panel keeps the count and opens to edit a direction's wording.
- **Progress lines are in plain words**, and the page works at phone width without scrolling
  sideways.
- **A reply with nothing written downloads the report of the action** in place of the outline as a
  document; once there is a draft or proposed claims, the reply downloads as before.

## [0.7.2] - 2026-10-06

### Changed

- **Settings has a card for cited references and patent search**, holding the two "without asking"
  switches and the search accounts, and one for OCR. They had grown inside the Updates card.
- **Settings uses the width of a large screen**: its cards flow into two columns at 1920 pixels
  and three at 2560, where one column left the right part of every card empty. On a laptop it is
  one column, as before.
- **In Discuss, the examiner's quoted words run as wide as the answer above them**, rather than
  stopping a fifth short of it.
- **Spacing**: the search account fields in Settings are styled like every other field and keep
  their width beside a long label; "Installed" and "None set up" line up with their labels; the
  prosecution record's dates no longer touch the edge of their panel; the cost panel's lines are
  evenly spaced; Restore and Delete in the trash no longer touch; and a page opened with no matter
  no longer shows an empty tab strip as a second rule under the header.

## [0.7.1] - 2026-10-06

### Fixed

- **A statutory double patenting rejection is read once and named as one.** A rejection "as
  claiming the same invention" under 35 U.S.C. 101 could appear twice in what the examiner said,
  once as a 101 rejection and once as double patenting, and be drafted twice. It now appears once,
  named as the paper names it.
- **A drafted reply no longer offers a terminal disclaimer for statutory double patenting**, which
  MPEP 804.02 says does not overcome it; it lays out an amendment and an argument instead, and a
  draft of your own that proposes one is flagged with the rule quoted.
- **Each item is drafted from the examiner's own reasoning,** not only the opening sentence of the
  rejection, so the reply answers the reason the examiner gave.
- **A sentence removed from a drafted unit is removed whole.** An abbreviation such as "U.S." or
  "No." could split a sentence, leaving a fragment at the start of the unit.
- **A rejection the examiner states without "is" or "are"** ("Claims 18 and 19 rejected under
  ...") is now counted, so the count of what the action states, and the items read from it, include
  it.
- **The check over a draft reply counts only an interview held in that action's round,** not one
  held after the reply was filed.
- **The claim listing is readable for a heavily rewritten claim.** A rewritten limitation is shown
  deleted whole and its replacement added whole, words a clause keeps stay unmarked, and a page's
  number and docket line no longer appear inside a claim.
- **The examiner's claims worksheet is no longer read as the claims,** so an action's citations are
  laid out against the claims the applicant filed before it, and a national-stage claims paper's
  running header ("WO ... PCT/...") no longer appears inside a claim.
- **Reading a long file history no longer stops partway** when you close the page or open another
  matter while it reads, and the time allowed grows with the number of pages.
- **Attaching the application keeps the file history** already loaded, with the references
  fetched for it and your draft reply.
- **The reply form under an action** has full-width text boxes, and each box and button is named
  for screen readers.

## [0.7.0] - 2026-10-04

### Added

- **Ask what the examiner cited.** In Discuss, a question such as "what did the examiner cite
  against claim 1 in the final?" now lays out the examiner's citations for that rejection,
  limitation by limitation, the same table as the button under each rejection. When the question
  does not name an action it uses the latest one with a prior-art rejection and says so; when more
  than one rejection fits, it lists them instead of choosing. No model is used.
- **The conversation can see the record arithmetic.** Where each parent limitation entered the
  record, how each drafted claim compares with its nearest parent claim, and numbers in the drafted
  claims found in neither the specification nor the parent claims are now part of what Discuss
  answers from. Choosing what to run now also takes the loaded file history into account.
- **The examiner's citations beside the reference's own words.** A rejection's citation table can
  now fetch the references it cites from Google Patents by number (the request carries the number
  and nothing else), and shows each reference's text at the examiner's locator: a published
  application's paragraph, the paragraphs naming an element number, and a granted patent's column
  and line read from its printed page, which is marked as approximate. Fetching asks each time
  unless you turn on the Settings switch; offline mode refuses it.
- **Search patents from Discuss, on your own account.** Set up a Google Cloud project (BigQuery) or a
  SerpApi key in Settings, then ask for a search in your own words. The search is written for you and
  shown, with where it would go, before anything is sent, unless you turn that off. Results list the
  documents the query returned with the paragraphs where its terms appear. A search says nothing
  about whether anything is new.
- **Install OCR from Settings** on a Mac with Homebrew; elsewhere Settings shows the command.
- **Searching with Google Cloud uses the login already on your computer.** If you have signed in with
  `gcloud auth application-default login`, searches run in that project with nothing to type into
  Settings; Settings and the confirmation before each search name the project. The confirmation says
  how much of your Google Cloud query allowance the search reads, and a search that would read more
  than a set limit (a search of the full description does) is refused before it reads anything.
- **A new policy for IT departments**, `DisablePatentLookups`, turns off fetching references and
  searching.
- **Score a claim set from Discuss.** It runs the scoring panel on your configured panel models
  and shows each model's score on its own, with the panel's limits. When only one model scored,
  it says so.
- **Help with the reply to an Office action.** Under each action: an outline of every rejection,
  objection, requirement and official notice it states, with the examiner's words; a place for your
  draft reply and proposed claims; a claim listing with status identifiers, additions underlined and
  deletions struck through; the specification's passages for a limitation you propose to add; and a
  .docx skeleton with each section on its own page. Ask "check my reply" in Discuss for the same
  checks.
- **Checks over a draft reply.** Each is a fact about the text, with the rule quoted beside it where
  one applies: items the draft does not mention, quotations not found in the action, the
  specification, the claims or the references you have, amended claims with no stated support or
  distinction, an interview the draft does not mention, rejected claims a reply to a final action
  leaves open, and sentences a rule or holding bears on (characterising "the invention", calling a
  document prior art, quoting words a claim does not contain, arguing one reference against a
  combination). None says whether an answer is adequate.
- **Draft the reply from Discuss.** Ask for it in your own words ("draft the reply to the final,
  claim 1 only"). It drafts each item of the action separately, on your configured model, from the
  examiner's citations and, for each reference you have, the passages nearest the claim's
  limitations, as units you adopt, edit or discard one at a time; adopting puts the text in your draft reply under the
  item's heading. Every quotation shown was found in its source; a unit with a quotation that was
  not is withheld and says so, and a sentence stating an outcome or citing law the tool cannot check
  is removed with a note. A statement that a reference does not describe something is shown with the
  reference's passages closest to the claim's words. Two parts of each draft are read from the
  claims with no model: which claims depend from which, and the limitations the other rejected
  independent claims recite in the same words. The draft says nothing about whether an
  argument will persuade.
- **The .docx export carries your draft reply** when you have one, with a last page listing what the
  checks found, to read and delete before filing.

### Changed

- **A new app icon.** The Dock, the Finder, the browser tab and the window's header now show the
  program's own icon, a document with the not-equal sign.
- **A reading lists every rejection the action states.** Where the model reading an Office action
  leaves out a rejection, objection or requirement that the action states in its standard form,
  the item is now added from the action's own statement of it and marked as such. Claim lists
  written with "&" are now recognized. References in a rejection statement are read whole.
- **Reopening a matter keeps each answer's result**, such as a citation table or a reading, not
  only the sentence written around it.
- **An answer that says why an amendment was made carries a note** that the record shows when a
  limitation entered and the ground of that round, and that why it was added is the practitioner's
  reading.
- **An answer that says a rejection is improper, or that claims will or should be allowed, carries
  a note** that the tool states no outcome. Above a drafted reply or a search, Discuss shows what
  was drafted or searched instead of a paragraph from the model.
- **A search is written one idea per group of terms**, searches the claims unless you ask for the
  abstract or the description, and reads "before 2019" as before January 1, 2019.

### Fixed

- **A citation to an element by its number shows the paragraphs about that element nearest the
  limitation.** It showed the first two paragraphs naming the number, which could be about something
  else entirely when a reference uses the number in several places.
- **A reference cited number first is known by its name.** An action that cites "US 8,991,523
  (Shen)", "US 2017/0280849 to Provost et al." or "US 2,461,121, “Markham,”" refers back to it as
  Shen, Provost or Markham, and the program had taken the first word, "US", as the name. The
  examiner's citations to such a reference were not placed beside it, and where an action cited two
  references that way a quotation of one could be reported as not found in the references you
  have.
- **Claims filed twice on one day are read as the action read them.** When a preliminary amendment
  was filed the same day as the application, the claims an action examined could be taken from the
  other paper, so an action rejecting claims 21-40 was shown beside claims 1-20. The paper holding
  the claims the action names is now used.

## [0.6.6] - 2026-10-02

### Changed

- **The examiner's citations are read without a model.** Opening a rejection's citations now
  matches each limitation to the examiner's restatement of it and reads the citation that follows,
  on this computer, instantly, with no model and nothing sent anywhere. It places a citation for
  far more limitations than the model-based reading it replaces, names the reference each
  citation follows, labels a citation to the application's own disclosure as such, and shows a
  citation the examiner gave once for several limitations as covering them. Paragraph marks that a
  scan misreads, lists of paragraphs (including several inside one bracket, "[0034-0038, 0107]")
  and element numbers are now read as citations. A reference the examiner misspells is still
  recognized, and a very short limitation is placed only where all of its words are restated.
- **A claim number a scan reads as letters is repaired** ("AO. (New)" for claim 40) when it is the
  next claim in sequence, so that claim no longer runs into the one before it.

## [0.6.5] - 2026-10-02

### Added

- **Each drafted claim against the parent's claims.** With parent claims pasted, every
  independent drafted claim now shows the parent claim it is nearest to (several, when the parent
  claims the same subject more than once), which of that claim's limitations it keeps, and any
  limitation that appears in no parent claim. With the parent's file history attached, each
  limitation also shows where it entered the record: filed with the application, or added in a
  dated response, with the ground that response answered. It is a word comparison with no model
  and no score, and it says what the claims contain rather than what to do about it. It appears
  under each claim in the browser and after the claims in `draft`, and as `parent_comparison`
  in `draft --json`.
- **Every item an Office action states, not only its rejections.** Asking what the examiner said
  now also reports each objection, each requirement (a restriction, an election of species, a
  requirement for information) and the action's own statements of claim status, each with the
  examiner's words shown as the paper prints them and checked against it. The reading counts the
  items the paper's own wording states and says when it lists fewer, so a missed item is visible;
  it also lists any pending claim it found no item or status for. Lines printed on the Office Action Summary form,
  whose checkboxes a scan does not show, are shown as form lines rather than as items. A file
  history read by an earlier version is read again, once, the next time it is asked about.
- **The action's own statements.** A final action's "made final" sentence and the period for reply
  are quoted from the paper; the period is never turned into a date. Where Patent Center's label
  and the paper's own statement disagree, both are shown.
- **What the rules say about each kind of item**, quoted beside it with the date its text was
  retrieved: where a rejection and an objection are reviewed, and what a reply to a non-final or
  final action is held to. Each quotation is checked against a copy of its source.
- **The examiner's citations, limitation by limitation.** For a rejection under 35 U.S.C. 102 or
  103, on request, each limitation of the claims that action examined beside the reference and
  passage the examiner cited for it. Every passage is labeled as cited by the examiner and not
  checked against the reference.
- **Restriction requirements are recognized and read** in a file history; they were previously
  listed as other papers and not read. Ex parte Quayle actions are recognized too.
- **Numbers in neither the specification nor the parent claims.** A drafted claim reciting a
  number found in neither is now listed under that claim, with the phrase around it.

### Fixed

- **Amended claim listings are read without their editing marks.** In a scanned claims paper, text
  deleted in double brackets, struck-through text, the underscores under inserted text and the
  page headers a listing repeats were read as claim text: deleted text counted as still present
  on the timeline, and a page header could be split into a limitation. All four are now removed
  before a claims paper is compared or split.
- **The file-history timeline uses the claim numbers printed in the paper,** and says which
  numbering it shows, rather than counting claims by position. It also lists a claim's preamble
  apart from its limitations, and recognizes an Advisory Action, so an amendment the examiner
  did not enter is credited to the response that did enter it.

## [0.6.4] - 2026-10-01

### Fixed

- **Opening the Mac app again brings the interface back.** Closing the browser tab leaves the
  program running, and clicking the app after that did nothing, because macOS sends a click on a
  running app to that app and this one has no window to show. The app now starts the interface
  as a separate background process and then exits, so every click is a fresh start: it finds the
  interface that is already running and opens it in your browser again. The same applies after
  an update installed from inside the app. **Stop** in the browser tab still quits it.

## [0.6.3] - 2026-10-01

### Fixed

- **The remote-model notice covers file histories.** With a remote model selected, the notice
  said your specification and claims leave the machine. Asking what the examiner said also sends
  the text of the file-history papers it reads, and the notice now says so.
- **Opening the app when its port is taken.** If something already held the port the interface
  uses, the app stopped with a network error and advice about something else. It now handles
  each case: a copy of this program that is already open is simply shown; an older version that
  is open is offered to be closed and replaced; and a port held by something that does not
  answer, such as an earlier copy started from its disk image after the image was ejected, is
  stepped around, with the app opening on the next free port and saying why. A port you chose
  yourself is never moved, and if it is busy the advice now says how to use another.

## [0.6.2] - 2026-10-01

### Changed

- **Continuation Drafter is now Patent Practitioner Tools.** It reads Office actions as well as
  drafting continuation claims, and the old name described one of those. The command
  (`continuation-drafter`), the download file names and your saved settings are unchanged, and a
  copy you update from inside the app keeps working as before. On a Mac, an updated copy keeps its
  old name in the Applications folder; if you download the new version instead, you will have
  both, and the old one can be deleted.
- **The places an IT department sets its policies moved with the name**, on Windows and on a Mac.
  Policies set under the 0.6.0 locations no longer apply; the new ones are on
  [patentcontinuation.com/security](https://patentcontinuation.com/security).

## [0.6.0] - 2026-10-01

### Added

- **An optional update check when the app opens.** Settings has a new switch, off unless you turn
  it on. When it is on, opening the app makes the same request as pressing Check for updates and
  shows a link in the header if a newer release exists. It never installs anything by itself, and
  offline mode refuses it.
- **Settings your IT department can enforce.** A firm can now require models on this machine
  only, turn off the update check, force offline mode, or name its own model server, through
  Group Policy or Intune on Windows and a configuration profile on a Mac. A practitioner sees
  which settings their organization has set, and cannot change them.
- **Release notes in the app.** Check for updates now shows what changed in the new release, not
  only its version number.
- **An offer to move the Mac app out of the disk image.** Opened straight from the disk image, the
  app asks whether to copy itself into Applications and open from there, because a copy left
  running from the disk image cannot be updated.

### Changed

- **Advice for a model server that is not running fits your machine.** It says to install Ollama if it is not
  installed, to open the Ollama app on a Mac or Windows machine where it is, and names the command only where that is the
  normal way to start it. The same advice appears on the command line, in the `models` report and
  in the browser.
- **Update is offered only where it can work.** A copy that cannot replace itself, because it is
  running from a disk image or from a folder you cannot write to, says so and why, instead of
  failing partway through an install.
- **Double-clicking the program on Windows no longer leaves a console window open**, and a problem
  at startup is shown in a dialog rather than printed to a window that closes.

### Fixed

- **A provider that declines to answer is reported as a refusal rather than as a bad answer.**
  Some endpoints answer a request they will not fulfil with an ordinary successful reply that
  simply contains no text. The tool accepted that as a completed generation, so the failure
  surfaced one step later as "no parseable targets" or "unparseable JSON", which reads as the
  model answering badly and sends you after the wrong remedy: the model, the format, the token
  limit. Both the local and the remote path now stop on an empty answer and report what the
  endpoint actually said, including the reason it gave for stopping and the prompt tokens it read,
  and the recovery steps no longer offer a larger token limit for a reply that was never
  generated. An empty answer is also no longer retried, because an endpoint that declined this
  request declines it again at the same price.
- **A scoring panel says when it was short.** A panel model that fails or declines is skipped and
  the run continues on the models that answered, which is the intended behaviour; but the report
  named every model that had been configured and gave no sign that one of them contributed to no
  score. The caveat now names any model that returned nothing and reports how many scoring calls
  produced a judgment, and the JSON payload carries the same facts: `panel_models` is the set that
  actually scored, with `panel_models_silent`, `judgments_scored` and `judgments_asked` beside it.
  No score changes; the means were always computed from the judgments that arrived.
- **`revise_loops` now reports the revisions that were actually taken.** It reported the number
  you asked for. So a run where three revise passes were requested said three whether three
  revisions were adopted, three were thrown away because the model answered in a shape the parser
  could not read, or the critique converged on the first look and none ran at all. Two drafters,
  one whose revisions are accepted and one whose are all discarded, produced identical JSON. The
  field is now the count adopted, with `revise_loops_run`, `revise_loops_discarded` and
  `revise_loops_configured` beside it, and a pass that produces nothing usable says so while the
  run is going rather than passing in silence. Same in the web interface, and the revise endpoint
  gained the two counts it was missing.
- **The revise prompt stopped showing the model a format it would then refuse.** It displayed the
  current claims as `[1] ... [2] ...` while the claims already carried their own numbers, so a set
  was shown double-numbered, and asked for "the full numbered claim set" with no example. A model
  that copied the format it had just been shown had its whole answer discarded and the prior claims
  kept, silently. The claim set is now shown the way the tool reads one back.
- **A model the server does not have is reported as that, and nothing else.** Asking for a model
  that has not been pulled produced `API error (status 404)` followed by the server's raw JSON. It
  now says which server was asked and which model it does not have, and the recovery steps are the
  ones for a missing model rather than advice worked out from the wording of the message. The same
  applies to an OpenAI-compatible server you run yourself. Three other kinds of 404 that are NOT
  about the model (a routing limit, a zero-data-retention limit, and a router's own temporary
  unavailability) keep the advice that is right for each of them.
- **The browser gets the same diagnosis the command line does.** When a failure is one the
  tool can name exactly, the web interface answers from what the client has established about
  it. For a server that reads only part of your specification, it leads with choosing a model
  whose window fits, since the size of input a model accepts is its context window minus the
  output budget, and says that nothing in the output would have shown you the specification
  was cut.
- **A failure with a specific diagnosis carries its full set of recovery steps.** Failures the
  tool can name exactly (a model that does not fit in memory, a server that read only part of
  your specification, an endpoint that returned nothing) printed a single next step, where every
  other failure carries at least two.

## [0.5.1] - 2026-09-30

### Added

- **A public patent to try it on.** The `samples` folder carries a granted application's public
  record: the Patent Center file history of 18/541,216 (US 12,299,058), exactly as Patent Center
  serves it, with its specification and its allowed claims. They let you try the whole flow
  before any client material goes near the tool. The download page walks through it.

### Fixed

- **v0.5.0 was assembled from two runs of the release.** One upload failed and the release was
  finished by a second run, so it went out without its Linux arm64 binary (since restored, byte
  for byte, to the checksum it was signed with), and its checksums file does not match its macOS
  binaries or its software bills of materials, which came from the other run. Those macOS
  binaries are genuine and signed, but on a Mac the command-line `update` refuses them, as it
  should. The Mac app updates normally. This release is built in one run, and a release can no
  longer be published unless every file its checksums name is attached and matches.

## [0.5.0] - 2026-09-30

### Changed

- **The Draft tab shows the directions first, and drafts only the ones you keep.** Drafting is
  the slow and costly part of a run, so the first press now finds the directions the
  specification supports and stops there. Each is listed with whether its supporting passage was
  found in your specification. Remove the ones not worth drafting, edit a direction's wording in
  the Continuation targets panel, then draft; only the directions you kept are drafted. Drafting
  straight through, as before, is one click away.

- **The web interface looks like the rest of the ObviouslyNot family.** Main buttons are black
  and turn cyan when you point at them, secondary buttons are outlined, panels have softer corners
  and a light shadow, labels are rounded tags, headings are stronger, and the ObviouslyNot mark sits
  beside the name. The dark theme has matching versions of each.

### Fixed

- **A prosecution-history reading no longer lists the law as art.** Reading an Office Action, a
  small model could report a statute, a rule or a court decision the examiner cited as if it
  were a reference of record. Those are now withheld and named as withheld; patents and
  publications, including a patent cited for double patenting, are unaffected.

- **Buttons were drawn in the wrong typeface.** Almost every button in the web interface, Draft
  Claims included, used the browser's default font rather than the interface's own.
- **Two things were hard to read.** The label naming a defect's type was white text on amber, and
  a secondary button's outline was too faint to show where the button ended. Both now meet the
  contrast the rest of the interface does.
- **A reopened matter said it had no drafted claims.** Opening a matter you had already drafted
  showed "Drafted Claims (0)" above its claims. The count now counts the claims on the page.
- **Opening a matter's link scrolled the top of the page away.** A bookmark, a reload or a link
  straight to a matter opened partway down, with the model picker and the tabs out of sight.
- **A ring outlined the whole page after every move between tabs**, and the cost of a matter and
  of the last run sat against the edge of their panel. Both are gone.

## [0.4.0] - 2026-09-29

### Added

- **Every proposed direction says what its supporting quote is.** Beyond whether a quote appears
  in your specification, the tool tells apart the situations that call for different work from
  you: the quote is in the specification; it is not there at all; its parts are
  each real but were never adjacent, so the model fused two true passages into a sentence your
  document does not contain; it appears in more than one place, so it does not locate anything;
  it is too short for a match to mean much; or it is in the parent claims rather than in the
  specification. Each points at different work: a fused quote, for one, can be checked by
  reading both passages.

- **Drafted claims are checked for two things a program can decide without asking a model.** A
  claim reciting a number that appears in neither your specification nor the parent claims is
  flagged with the surrounding text, because an invented quantity reads perfectly well in
  otherwise correct prose. And a direction wholly contained in another is flagged as
  redundant, so that near-duplicates are not several readings of one decision. Both report
  what they found and where; neither is a verdict, and every judgment about what a finding
  means remains yours.

- **Small local models are asked for output in a shape the server enforces.** Where the server
  supports it, the request now carries the structure of the expected answer rather than only
  describing it in words. Measured while building it: a small local model returned an empty
  result on a weakly worded prompt and returned usable output for the same prompt once the
  shape was enforced. Servers that do not support it are unaffected.

- **A run now says what happened to it rather than only that it failed.** Before a long run
  starts, the tool checks whether your model server has a model wedged past its own unload
  time, which is the state in which every later call waits behind it and reports a timeout
  that looks like a slow model. It reports and never refuses, because a clock can drift. A
  reply that was cut off mid-answer is now identified as truncated rather than reported as a
  parsing failure, and failures are grouped by what you would do about them, so a network
  problem and a model refusing to answer no longer read the same.

- **Every drafting run now reports how much of your specification it actually read.** A line
  at the end says what percentage of the document the located supporting quotes touch, and
  where the largest stretch nothing cited begins. The tool could already tell you that a
  proposed direction was fabricated; it could not tell you that it never looked at column 7,
  and for a tool whose job is finding unclaimed matter that is the more expensive silence.
  It is a disclosure and not a score: a low figure on a specification with little unclaimed
  matter is correct.
- **A specification too large for your model can now be read in overlapping windows instead
  of being refused.** Off by default, because a model that can hold the whole document should
  get the whole document, and set `CD_WINDOW_LARGE_SPECS=1` when the alternative is not
  running at all. Windows overlap, by enough that a supporting quote is not cut in half at a
  boundary. Every window is accounted for, including the ones that produce nothing, because a
  window that quietly vanishes leaves a result that looks clean and is smaller than it should
  be, and the run tells you the count rather than keeping it. A windowed run says so while it
  is running, because it is a degraded mode and should not be mistaken for an ordinary one.
  If every window fails, that is reported as a failure: a model server that was unreachable
  for the whole run must not read as a specification with nothing left to claim.

- **`continuation-drafter compare`, which asks which of two drafts is the better drafting job
  and tells you how sure it is.** It controls for the fact that a judge can answer differently
  depending on which draft it is shown first, which is a property of the model rather than of
  your claims.

  It reports one of three things: that one draft is better, that it could not find a
  difference, or that it could not tell, with the reason. "Could not tell" is a real answer
  and will be a common one. It also reports how consistent the judge was with itself, which is
  the number that says whether to trust the rest.

  Measured while building it: comparing a draft **against a copy of itself**, a small local
  model agreed with itself on one pair in eight, while a larger one agreed every time and
  answered tie on every pair. The small model, scored the old way, would have produced a
  confident-looking preference between a document and itself.

  **The larger model's run still came back "could not tell", and that is the tool working
  rather than failing.** Eight comparisons cannot establish that two things are equivalent,
  however unanimous they are: showing a difference is cheap and showing sameness is expensive,
  so a run needs roughly a hundred comparisons before "could not find a difference" is an
  answer the numbers support. A tool that reported "they are the same" from eight unanimous
  ties would be telling you something it does not know.

- **`continuation-drafter bench`, which measures whether your model server runs requests at
  the same time or one after another.** It sends a few short requests both ways and reports
  the difference. This matters because a multi-model panel is several requests: on a server
  that runs them together it finishes in a fraction of the time, and on one that queues them
  it does not. Which yours does depends on the server and the model format, not on this tool,
  so it is measured rather than assumed.
- **Panel scoring can run its model calls together.** Off by default, because raising memory
  use on a machine that may already be near its limit should be a choice you make after
  seeing your own number. `bench` tells you whether it is worth setting, and prints the
  setting to use. Measured on one machine: a two-model, two-round panel went from 58 seconds
  to 19. The revise loop stays sequential, because each pass reads the previous pass's output.

- **Local models on any OpenAI-compatible server, not only Ollama.** `--provider local-openai`
  points the local path at mlx-openai-server, vllm-mlx, llama.cpp's `llama-server`, LM Studio,
  LocalAI or SGLang, with no API key. On Apple silicon these are the servers that run several
  requests at once; Ollama's MLX engine handles them one at a time. Set
  `CD_LOCAL_OPENAI_BASE_URL` if your server is not on the default port.

  **Whether this counts as local is decided by where the request goes, not by the name.** If
  the address you configure is not on this machine, the tool says so before your
  specification is sent and treats the run as remote, because a machine on your own network
  is still across a network.

- **Repeated work on one specification is cheaper and faster.** Most of what the tool sends a model
  is your specification, and it is arranged so a model server or provider can reuse the part it
  has already read: on a local model, later passes
  over the same specification spend seconds reading it instead of most of a minute; through
  OpenRouter, Claude reads it from its prompt cache after the first call, which made a follow-up
  question in the local web UI about an eighth of the cost. Measured before shipping, drafts scored
  within the benchmark panel's margin of each other with and without the change.

- **The revise loop does less work and stops sooner.** Each pass rewrites only the claims that need it,
  leaves the rest exactly as they were, and stops when another pass would not help. A rewrite that damages the
  claim it replaces is refused and the original kept. Measured on a small local model over six
  specifications: the five that both versions finished took 18% less time, and the sixth, which
  the old loop could not finish inside its time limit, now finishes. A deletion, or an instruction
  you give, still revises the whole set.

- **OpenRouter can be limited to the hosts you choose.** OpenRouter hands each call to one of the
  companies hosting the model, and may choose a different one each time: a Claude model there is
  hosted by Anthropic, Google, Amazon and Microsoft. `CD_OPENROUTER_PROVIDERS` names the hosts you
  allow and `CD_OPENROUTER_ZDR=1` allows only hosts that keep nothing; both are also in the web
  interface's Settings. The note printed before a run says which applies, and a limit no host
  meets is refused before anything is sent, with advice on what to change.

- **Check for updates, and install one after it verifies.** Settings has a Check for updates
  button, and `continuation-drafter update` does the same from the command line. Nothing is
  checked unless you ask; the check is one request to github.com carrying nothing about you, and
  offline mode refuses it. Before anything is replaced, the release's checksums must carry a
  valid signature from the key built into your copy, the download must match its checksum, a Mac
  download must carry Apple's signature for this publisher and pass Gatekeeper, and the new
  program must report the version it was fetched as; if any check fails, nothing changes. The
  web interface restarts itself into the new version. This release is the first to carry it, so
  it is the last one you download by hand.

- **A run ends by saying what it cost and where the specification went.** Every command that
  calls a model, and the web interface after each drafting run, revision, critique or
  conversation turn, reports the model calls made, the tokens read and written, the cost as the
  provider reported it, and the companies that served the calls, which through OpenRouter can be
  more than one. A run on your own computer reports $0 beside what the same tokens would cost on
  a leading hosted model at its list price, dated. On the command line it is printed last, and
  also when a run fails partway; `draft --json` carries the same figures. In the web interface each
  matter also keeps a running total of what it has cost so far and which companies received its
  specification, shown while the matter is open.

- **Per-call cost and cache use in the request log.** With `CONTINUATION_DRAFTER_LOG_REQUESTS=1`,
  each line now shows the cost the provider reported for the call, how much of the prompt was read
  from or written to a prompt cache, and, on a local model, how long it spent reading the prompt
  and loading the model.

### Changed

- **A prompt cache holds your specification for a while after a call returns, and the tool now
  asks for the shortest retention each provider offers it.** With an OpenAI key the tool asks for
  in-memory retention; OpenAI's newer models refuse it (gpt-5.5 keeps a cache for up to 24 hours,
  gpt-5.6 and later for 30 minutes after last use), and the tool then proceeds without the request. For Claude through OpenRouter the cache lasts up to an hour after its last
  use. The setup page for remote providers now says what each provider keeps.

### Fixed

- **The confirmation before a remote run named OpenRouter whatever provider you had chosen.** It
  now names the provider that will receive the specification, as the banner above it already did.

- **`bench` no longer counts the time to load your model as evidence that your server
  batches.** It timed a run of calls one after another, then the same calls at once, and
  started the first timer on the very first call. If the model was not already in memory,
  loading it landed entirely in the first measurement. On one machine that reported four
  eight-token calls taking 237 seconds against 2.2 seconds, a ratio of 108x, and recommended
  raising concurrency on that basis. It now makes one throwaway call first, and the same
  machine reports 0.6 against 0.3, a ratio of 1.8. The recommendation was the thing at stake:
  raising concurrency on a server that does not batch buys no speed and raises peak memory,
  which is what this command exists to help you avoid.

- **Runs against a local model no longer reload the model between passes.** Ollama unloads and
  reloads a model whenever the requested context window changes, and this tool sized that window
  from the exact length of each prompt, so no two passes of a run asked for the same one. Two
  consecutive passes over one specification asked for windows nine tokens apart, and the model
  was moved in and out of memory between them. The window is now rounded up to a fixed step, so
  the passes of a run ask for the same one and the model stays where it is. Each pass still sends
  the same text, instructions and output budget; what changes is how much of a run is spent
  waiting, and the larger your model the more of it there was.

- **Drafting no longer comes back empty on some local models.** The shared prompt layout sent
  one system message for every step of a drafting run, and it told the model to answer in JSON.
  Two of those steps ask for numbered claim text, not JSON, and on at least one local model the
  drafting step returned a JSON object of claims instead: a complete, correct answer in a
  container the tool does not read, so the run ended with "drafting produced no claims". Each
  step now names the shape it wants, the shared message no longer names one for everybody, and
  a claim set that arrives as JSON anyway is read rather than discarded.

- **Prosecution-history questions are answered from the whole paper.** The record reading was
  focused by the first question asked and then reused for later ones, so a follow-up about other
  claims could be told the paper said nothing about them. Small local models also failed to read
  some Office Actions at all, returning a field in a form the tool rejected.

- **Saving a setting in the web UI no longer switches off an exported environment switch.**
  Choosing a model saved the settings and, in doing so, cleared `CD_NO_LICENSE_RENEWAL` or the
  request log if you had set them in your shell.

- **The note about a specification leaving your machine no longer appears when it does not.**
  It was shown for any provider other than Ollama, which was true of every provider until a
  local OpenAI-compatible server became one, and it then announced that a specification sent
  to your own computer had left it. It now follows the destination.
- **The deprecated `OPENAI_BASE_URL` redirect.** Pointing that variable at a local Ollama
  endpoint still works and is no longer the way to reach a non-Ollama local server: use
  `--provider local-openai`. The old route could not work for those servers anyway, because
  the Ollama client speaks Ollama's own protocol.

- **A long run is no longer cut off by a deadline nothing could move.** A run carries a
  deadline for each model call and one for the whole run, and the two were set separately:
  20 minutes per call, retried once, inside a flat 30-minute run. A first call could spend
  20 of the 30 minutes and the retry be killed mid-attempt, and in the local web UI the run
  deadline was hardcoded, so no setting could lift it. The run deadline is now derived from
  the per-call one so that a call and its retry always fit (45 minutes at the default), and
  `CD_RUN_TIMEOUT_SECONDS` or `--timeout` overrides it. The recovery steps now say which of
  the two deadlines stopped a run and name the setting that moves that one. Reported by a practitioner
  running a large local model in the web UI.
- **Eight more operations could not finish on a slow machine, for the same reason.** An
  audit after the fix above found every other run-level deadline in the binary set
  independently of the per-call one: five web handlers (chat, streamed chat, best practice,
  critique, limitations) waited ten or fifteen minutes on calls allowed twenty, so the
  operation was killed while the model was still legitimately working, and three commands
  (`critique`, `bestpractice`, `judge`) defaulted to exactly twenty, which funds one call
  with no margin and no retry. All are derived now, and a guard refuses a literal deadline
  anywhere in the binary unless it is recorded as a different kind of wait (a model
  download, a shutdown, a probe that degrades to "not detected").

## [0.3.0] - 2026-09-18

### Added

- **The parent's prosecution history, from Patent Center.** Attach the "download all
  documents" PDF to a matter and the tool reads its bookmarks to find the papers a
  continuation decision turns on: the Office Actions, the responses with their claim
  listings and remarks, the Notice of Allowance, and the references of record. Every page
  of such a file is an image; the pages are read from a text layer if you have run
  text recognition over the file, or by tesseract if it is installed on your machine, with
  each page passed on standard input and nothing written to disk. A paper that cannot be
  read says why. Nothing is sent anywhere.
- **Where each limitation of the parent's claims entered the record.** With the parent's
  claims as allowed or issued in the matter, the Prosecution record panel shows, for every
  limitation, whether it was in the claims as filed or added in a response, which Office
  Action that response answered, and whether the allowance followed. These are facts about
  dated papers. What they mean for a continuation is your reading.
- **"What the examiner said."** A Discuss skill that reads an Office Action or Notice of
  Allowance and reports which claims were rejected, on what ground, over which references,
  and what the reasons for allowance credited, each with a quotation checked against the
  paper. It reports the record and never whether the examiner was right or whether an
  amendment was needed; a model's attempt to say so is withheld and shown as withheld.

### Fixed

- PDF pages are read in the order the document's page tree gives them, not by object
  number. The two orders had coincided on every file tried, so this had never shown.
- An upload larger than the limit is refused with a message that says so. It was cut at
  the limit with no error and then refused for the wrong reason.
- PDF streams whose `stream` keyword is followed by a bare carriage return, image
  dictionaries whose filter is a name, and dictionary keys that are prefixes of their
  neighbours (`/Decode` inside `/DecodeParms`) are all read correctly. Each of these was
  found on a real Patent Center file.
- LZW-compressed PDF streams decode with the early-change variant PDF uses by default.
- **A long specification on the recommended local model finishes.** Each call to a local
  model had a ten-minute deadline, and the 32 GB tier's recommended model was measured at
  up to twelve minutes for one draft, so a practitioner following that recommendation on
  a long specification saw "after 2 attempts, each timing out" and was told to pick a
  smaller model. The per-call deadline is now twenty minutes, the error names the
  variable that raises it (`CD_REQUEST_TIMEOUT_SECONDS`) instead of the run's `--timeout`,
  and the recovery steps for a call that timed out lead with that variable before they
  suggest a shorter specification or a faster model. Reported by a practitioner on a 64 GB
  machine.
- A specification that does not fit the model's context window is answered with the right
  recovery steps: choose a larger-context model, or lower the output cap to raise the input
  ceiling. It was answered with the truncation advice, which told the reader to raise the
  output cap and so made the refusal more likely.

## [0.2.4] - 2026-08-29

### Added

- **A bill of materials with every download.** Each binary now ships an SBOM listing every
  library inside it, with versions, in the standard SPDX format. It detects nothing by
  itself; it is what lets you answer "does the build I am running contain this" months
  from now, when an advisory lands against a library, without rebuilding anything. The
  documents are covered by `checksums.txt` like every other file.

### Changed

- **The download page now leads with your own operating system.** The button, the
  instructions, the command examples and the order of the binary list all follow the
  machine you are reading on. A Windows visitor was previously offered a macOS `.dmg` as
  the only button on the page, with commands underneath that their shell could not run.

- **A page explaining what is checked, and how you can check it.** Where your
  specification goes, who signed the download, the published SHA-256, and the
  vulnerability scan that gates a release. All of it was already true and all of it was
  buried inside the install steps.

### Notes

- **Nothing about drafting changed.** The pipeline, the models, the skills and the local
  web UI are identical to 0.2.3.

## [0.2.3] - 2026-08-28

### Changed

- **The Windows binary is signed.** Windows Defender and SmartScreen blocked the previous
  download, because the `.exe` carried no signature at all: the macOS builds were signed and
  notarized and Windows had nothing. Releases are now signed with an Azure Artifact Signing
  certificate issued to Geeks in the Woods, which is the name Windows shows as the verified
  publisher. The signature is timestamped, so it keeps verifying after the signing
  certificate itself expires.

  The release refuses to publish an unsigned Windows binary rather than shipping one quietly.
  It asks Windows itself whether the signature verifies, and requires both a valid status and
  a timestamp before the release leaves draft. A signing step that silently matched nothing
  is how an unsigned macOS binary shipped in v0.1.3.

- **`checksums.txt` changes for the Windows entry.** Signing rewrites the file, so its hash is
  not the one an unsigned build would produce. Verify a download against the checksums
  published with the same release, never against an earlier one.

### Notes

- **0.2.2 was tagged and published nothing.** Its Windows signing step failed on a path bug,
  and the pipeline did what it is built to do: the release stayed a draft rather than
  publishing a binary that was unsigned or whose checksum did not describe it. There is no
  0.2.2 download and there never was one.

- **Nothing about drafting changed in this release.** The pipeline, the models, the skills and
  the local web UI are identical to 0.2.1. If Windows was not blocking your download, there is
  nothing here you need.

## [0.2.1] - 2026-08-26

### Added

- **Claims are laid out one element per line.** A claim sets out its elements separated by
  semicolons, and the page was showing all of them as a single paragraph: one claim measured
  3,284 characters as an unbroken block. Each element now begins its own line, indented, which
  is the form the rules prescribe for a filed claim and the form a practitioner reads. The
  wording is untouched; only the whitespace differs. Word, PDF and the plain-text export carry
  the same layout, and so does Copy.

- **You can check claims without rewriting them.** The only thing you could do with a drafted
  set was ask a model to revise it, which changes your claims. There is now a check that
  reports what is wrong and alters nothing, offered first on claims nothing has reviewed and
  alongside revising when findings exist.

- **A list of your claims, beside them.** Each row shows the claim number, whether it is
  independent or which claim it depends on, what distinguishes it, and how many findings it
  carries. Clicking one jumps to it.

- **Answers in the Discuss tab are formatted**, with headings, lists, bold and quoted terms shown
  as such.

### Changed

- **A revision shows only the elements that changed.** A rewrite touching two elements of ten
  was rendered as the entire claim in red and green; the untouched elements now sit quietly
  and the changed ones stand out.

- **Claims and answers use more of the window.** Both were held to the width of a paragraph of
  prose, which suits an essay and not a claim.

- **The page says what to do next in every state**, including when a claim set has been drafted
  but not reviewed, and it always offers a way to open the conversation about it.

### Fixed

- **A drafting run's work reaches the matter it belongs to.** Claims, findings, craft flags and
  continuation targets were computed and then written nowhere, so the Discuss tab could see
  none of it and the monthly counter could not tell a re-run from a new matter.

- **A file dropped onto the page is saved.** Choosing one with the file picker saved it;
  dropping the identical file did not, which was invisible until the Discuss tab reported
  having no application.

- **A review that fails says so.** When the critique pass could not complete, the page showed
  no findings and no explanation, and reopening the matter then reported the claims as
  reviewed and clean. Whether the check actually ran is now recorded and shown.

- **A malformed reply from the model is asked again.** Roughly one review in eight came back
  with a stray character that made it unreadable, and the whole review was discarded for it.
  The retry also varies its sampling, since repeating an identical request often produces the
  same answer.

- **Errors say what happened and keep the evidence.** A failed review reported only a byte
  count. It now distinguishes a reply that ran out of room from one that was never valid, and
  quotes what came back.

- **A reference to a section of your specification is no longer mistaken for a citation of
  law**, and a reference to the parent's claims is no longer reported as invented.

- **Asking how to improve a claim gets claim language**, not a refusal about filing strategy.

## [0.2.0] - 2026-08-25

### Added

- **OpenAI and Anthropic join OpenRouter as cloud providers.** Choose with `--provider
  openai|anthropic|openrouter`, or pick a provider tab in the model picker. Each reads its own
  key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`) from the environment or
  from the same private config file, and the web interface can save one for you. Nothing about
  where keys come from has changed: never a flag, never a log, never the repository.

  **Every command you already use keeps working.** With no `--provider`, the model string
  still decides exactly as before: a colon tag runs on this machine, a slash slug or a bare
  vendor prefix goes to OpenRouter. The flag exists because the model string cannot express
  the new choice: `anthropic/claude-opus-4` is OpenRouter's own name for that model, so the
  same text would name two different destinations.

- **The privacy note names the provider and the endpoint.** It said "the remote provider",
  which was as specific as it could be when there was one. With three, the single fact it
  exists to convey is which company receives your specification, so it now says so, in the
  terminal and in the browser.

- **The model picker lists each provider separately and curates what it shows.** Text models
  only, no purpose-built variants (codex, search, deep-research), no billing or preview
  variants, and nothing much older than the previous generation. OpenRouter is further limited
  to the frontier labs, which is an editorial judgment rather than a popularity ranking:
  no usage data is published, so no such ranking can be computed. With an empty search box you
  see the fifty most recent and a count of the rest; searching reaches the whole curated list.
  Every provider pane also has a box to name a model directly, which reaches past the catalog.

- **Discuss can look for broader scope in claims you already have.** Ask how to widen a
  claim and the tool works through four moves against your existing claims: who performs the
  reciprocal or downstream operation, which limitations describe one implementation rather
  than the invention, whether a per-element step can be claimed as an aggregate, and whether
  the structure the process produces can be claimed instead of the process. Until now the
  only mapping pass looked away from your claims, at what else the specification disclosed,
  so a question about the claims themselves had nowhere to go.

- **Discuss can report which limitations are narrowing you for nothing.** Ask what a claim
  set gives away and the tool reads each limitation against the specification and reports the
  ones the disclosure does not require: a specific term where a broader category is
  disclosed, a step tied to one component that could happen elsewhere, a recited mechanism
  where only the result matters, or an "each" the disclosure says can be a portion. Each
  finding names the sentence of your specification that supports the broader alternative and
  says whether to widen the claim or keep the narrow position as a dependent claim. Available
  in the conversation and at `POST /api/limitations`.

- **Discuss can describe what keeping your current claim center would look like.** Not every
  continuation goes somewhere new. Ask about filing another application on the same invention
  and the tool states the inventive center as a workflow, identifies whether the entity you
  nominally claim (a server, a backend, a service, a client) is essential or merely what
  happens to execute it, points out recitations that only establish that software runs on a
  computer, and names which existing dependent claims are worth carrying forward. It never
  recommends preserving: whether your current center deserves another family member turns on
  commercial and prosecution judgment it cannot see.

- **The broadening pass considers two more moves.** Alongside actor, abstraction, granularity
  and artifact, it now asks which phase of the system's life is unclaimed (provisioning,
  configuration, update, migration, expansion, recovery, retirement) and which other product
  disclosed in your specification could perform the same role, since a role can stay identical
  while the product performing it changes.

- **The continuation directions found for you are listed beside the conversation**, each
  labeled with whether its supporting quote was located verbatim in your specification, and
  each removable. Directions you keep are what the drafting pass writes claims to.

### Changed

- **What you write in a message now reaches the pass that runs.** Previously every pass ran
  on the document and the tool's own analysis, and your wording was discarded before the
  model saw anything, so a paragraph of drafting instructions changed nothing. It now steers
  the pass it triggered.

- **The assistant no longer suggests what to do next.** It was recommending capabilities of
  this product without ever being given the list of them, so the names were invented. The
  next steps beside your reply are derived from what your session actually contains, and are
  now the only place that advice comes from.

- **Drafting asks for a second statutory class where your specification supports one.** Of
  nine real continuations examined, six pair a method claim with a device, system or
  computer-readable-medium claim, and the drafting prompt had never raised the question. A
  method claim reaches the party performing the steps and a device claim reaches the party
  making or selling the thing, so a family in one class leaves the other party unreached. It
  is conditional: a method the specification never embodies in a described device does not
  earn a device claim, and padding a class with a restatement of the first claim is forbidden.

### Fixed

- **A claim set always comes with dependent claims.** Drafting from a single direction
  produced one bare independent claim and no fallback positions, because the instruction
  asked for a set of three or four independents and the model read it as inapplicable. A
  family without dependent claims is missing the claims that matter when the independent one
  is rejected. Drafting from one direction now yields that claim plus two to four dependents,
  and a set that comes back without any says so.

- **A large specification no longer fails with an error about the connection.** On
  specifications over roughly 150 KB the local model could stop mid-answer after producing a
  usable result, and the tool discarded it and retried four more times before reporting a
  transport error. The usable part is now kept, and a stop that carries an answer is no
  longer treated as a temporary glitch worth repeating.

- **Describing a problem in a claim is enough to have it fixed.** Asking to rewrite a claim
  you had just described a defect in was refused with a request for a critique first, even
  though the rewrite never used one.

- **The first document attached to a matter is no longer announced as a replacement.** It read
  "Replaced the document with ..." and drew a divider saying everything above it described a
  document no longer loaded, above a transcript with nothing in it. A matter has an identity
  from the moment you create it, and that was being read as a conversation already holding
  something.

- **Reopening a matter shows what it is working from.** The row naming the loaded application
  stayed hidden on a matter opened from the sidebar, and attaching a second document to one
  discarded the earlier exchange while the transcript stayed on screen.

- **A run that times out twice now stops instead of timing out five times.** A timeout can be
  a busy machine, and one retry still covers that. It can equally be a property of the request,
  and then every further attempt re-sends the same document and waits the same deadline for the
  same answer. On a 660 KB specification that cost fifty minutes locally to learn what the first
  attempt had already established, and would have cost longer on a remote provider.

- **A timeout no longer tells you to start a model server that is already running.** The advice
  now leads with the size of the specification, which is what a timeout on a retry usually
  means: a document can fit a model's context window and still take longer than any deadline.
  Timeouts from remote providers previously produced no specific advice at all.

- **Advice about remote models names every provider.** Two messages still said a remote model
  runs on "your own OpenRouter key" after OpenAI and Anthropic were added.

- **A model on your own machine no longer asks for a cloud key.** Selecting a local model
  while a cloud provider was saved as the default produced "model \"gemma4:26b\" on provider
  \"Anthropic\" needs ANTHROPIC_API_KEY", which is a fair question to be confused by: it did
  not need one. A model name carrying a colon is Ollama's own naming and says where it runs,
  so a saved default no longer overrules it. **With a cloud key already saved this was worse
  than an error**, because the specification would have been sent to that provider while the
  model chosen was sitting on the local disk. Naming a cloud provider explicitly still works
  and now says plainly that the provider does not use that kind of name.

- **The model picker and the tool agree about where a pass will run.** The provider chosen in
  the picker was saved in the browser and never read back, so after a reload a remote model
  was tagged with a provider name that no longer existed, and a computed default told the
  browser one thing and the tool another. Both now record the same choice, and a provider name
  the tool does not recognize is refused when it is set rather than surfacing later as a
  failed drafting run.

- **A revision you keep is now actually kept.** Revising produced a proposal, and the button
  that adopted it changed only the page in front of you. Reloading brought the previous claims
  back, and the Discuss tab, which works from the matter, went on answering about the claims
  you believed you had replaced, with nothing saying so. Keeping a revision now saves it, and
  Undo saves the originals back, so the conversation and the page never disagree about which
  set is current. The button also names what it does: it said "Put these in the claims box",
  and that box had been removed some time ago.

- **The draft page says what to do next in every state it can be in.** One notice did the work
  of three. After a revision it still read "Next step: act on the findings below" above the
  proposal it had just produced, and pressing that button again would have started over from
  the original claims and discarded the proposal. When nothing was flagged it said nothing at
  all, so a clean set of claims simply ended the page. There are now three: revise the
  findings, go and read the revision that is waiting, or, when nothing is flagged, ask about
  the claims or export them.

- **A dropped file is saved to the matter, the same as a chosen one.** Attaching a document by
  clicking Browse saved it; dropping the identical file on the same box did not. Drafting
  worked either way, because the page sends its own copy of the text, so the difference was
  invisible until the Discuss tab, which works from the matter, answered "that needs
  specification, which this session does not have" about a document plainly on screen.
  Dropping a file also names an untitled matter now, which only the Browse path did.

- **A drafting run's work reaches the matter it belongs to.** Everything a Draft run computes,
  the claims, the findings, the craft flags and the continuation targets, is saved to its matter,
  so the Discuss tab can use it and the monthly counter tells a re-run of a matter from a new one.

- **The continuation targets a drafting run identifies are kept and shown** in the rail, with
  the same in-spec or strategy badge as everywhere else. A run fills an empty rail and never
  replaces targets you have edited, since those are what the conversation drafts from.

- **A reference to a section of your specification is no longer mistaken for a citation of
  law.** The tool replaces any answer that cites a statute, because an unchecked citation is
  the least reliable thing it could show you. It was reading "supported by Section 10" and
  "Sections 14 and 20 of the application" as citations, so a full claim-by-claim analysis was
  thrown away and you were told the tool had tried to quote law when it had not. Real
  citations are still caught, including invented ones.

- **A reference to the parent's claims is no longer reported as invented.** The tool warns when
  an answer mentions a claim number that does not exist. It counted only the drafted set, so
  with ten drafted claims and a parent numbered to twenty, "drafted claim 8 captures elements
  from the source claims 14 and 20" was flagged as unreliable. That comparison is the tool's
  purpose, and the warning was discrediting correct work.

- **Asking how to improve a claim gets claim language, not a refusal.** "How can I improve
  them" was answered with "I cannot advise you on whether to file certain claims", because the
  rule against advising on filing was being read as covering how to word a claim. A filing
  decision is whether to pursue a claim and remains yours; how to word one is drafting, and
  drafting is what this tool is for. It still does not assess patentability, novelty,
  non-obviousness, eligibility or infringement, and still does not quote law.

- **PDFs printed from a browser can be read.** A patent application saved as a PDF from
  Chrome or any Chromium-based browser was refused as unreadable, with a message suggesting it
  was a scan. It was not: the text was there and other readers extracted it cleanly. Five
  separate faults in the PDF reader had to be corrected together, since each one alone left
  nothing usable. Hex-encoded text, which is what a browser writes, was skipped entirely.
  Character ranges in a font's character map were ignored, and a range is how a font describes
  an alphabet. Every font in the document was read through one shared table, so subset codes
  from one font were decoded as another font's letters. Images were parsed as though they were
  text. And each line was broken wherever the writer moved the cursor, which this kind of file
  does for every single character.

- **Ligatures no longer break the check that a quotation is real.** Text extracted from a PDF
  carries typographic ligatures, so "satisfies" arrives as a word containing one combined
  character. The supporting passage recorded for a target is verified by matching it against
  the application word for word, and a passage written with ordinary letters could not be found
  in text spelled with ligatures, so a target with a perfectly good quotation was reported as
  having none. Extraction now folds them to ordinary letters, as other PDF readers do.

## [0.1.7] - 2026-08-21

### Fixed

- **The browser tab icon is the current logo again.** The local interface shipped an
  earlier mark on an opaque white plate while the website carried the not-equal mark, so
  the tool you ran looked like a different product from the one that described it, in the
  tab you leave open for a whole drafting session. It is now the same mark, transparent,
  and 1 KB instead of 70 KB.

## [0.1.6] - 2026-08-21

### Added

- **The macOS app has an icon.** The ObviouslyNot not-equal mark, in the brand gradient,
  on a rounded plate. It shipped in 0.1.5 with the generic application icon, which on the
  artifact whose whole job is to look trustworthy at first contact is the first thing a
  practitioner sees.

## [0.1.5] - 2026-08-21

### Added

- **A macOS app you open by double-clicking it.** Download
  `continuation-drafter-macos.dmg`, drag **Continuation Drafter** to Applications, and
  double-click it: the drafting interface opens in your browser. No Terminal, no
  permissions to change, and one download that runs on both Apple silicon and Intel.

  This exists because the previous release could not be opened that way and never could
  have. A binary downloaded through a browser arrives without an execute bit, and a bare
  file has no bundle, so double-clicking it opened a text editor showing the program's
  raw bytes. Signing fixed a different problem (macOS killing the file silently) and left
  this one untouched.

  The app is signed with a Developer ID certificate, notarized by Apple and **stapled**,
  so first launch needs no network check. macOS still asks once whether you are sure you
  want to open something downloaded from the internet; the button is **Open**.

  It has no Dock icon, because it runs no window of its own. Press **Stop** in the
  browser tab to shut it down.

- **A Stop control in the web interface.** The only way to end a session started from the
  app: there is no terminal to interrupt and no Dock icon to quit.

### Changed

- **The command-line binaries are unchanged and still published.** They remain the right
  download for a terminal, a script or CI, and the install steps for them are the same.
- **`CD_PORT` now applies to a bare invocation**, not only to `serve`. It set the port for
  one of the two ways of starting the interface and silently did nothing for the other.

### Fixed

- **Starting the interface twice no longer fails to bind.** A second double-click, or a
  second `continuation-drafter` in another terminal, now opens the browser at the session
  already running instead of reporting that the port is in use.

## [0.1.4] - 2026-08-21

### Added

- **The macOS binary is now signed and notarized by Apple.** Downloading it no longer
  produces the "Apple could not verify" dialog, whose default button is *Move to
  Trash*. Nothing has to be done to the file after downloading: no `chmod`, no
  clearing of the quarantine flag, no Terminal at all if you do not want one.
- **Running `continuation-drafter` with no arguments opens the drafting interface in
  your browser.** Drafting, per-claim critique, scoring and the multi-model panel are
  all there, and the models it offers are the ones already installed on your machine.
  The command line is unchanged and `--help` still lists every command; a bare
  invocation from a script or CI still prints usage and exits rather than starting a
  server.

### Changed

- **`models` now recommends a model you already have.** It reported the installed
  count and then suggested downloading something else, which on a machine with a
  full Ollama library meant being told to fetch tens of gigabytes for no reason.
- **The command list is grouped**, with the interface, model check and drafting under
  "Start here" instead of twelve commands in alphabetical order.

### Fixed

- A next-step loop, and duplicate steps, in the guidance printed after a command.
- `upgrade` advertised a purchase in its help text while correctly refusing to make
  one, since there is nothing to buy.

## [0.1.1] - 2026-08-18

### Security

- **The local web UI now refuses cross-origin and non-loopback requests.** Any web
  page you had open in another browser tab could previously POST to the tool's
  local server. The damaging case was the Ollama host setting: a hostile page
  could point it at a machine it controlled, and every later run of a *local*
  model would then send your specification there while the tool still reported it
  as local. Requests must now come from a loopback origin and be addressed to a
  loopback host, which also closes the DNS-rebinding variant. If you reach the UI
  through a hostname or a proxy, use `http://127.0.0.1` directly.
- **The configuration file's permissions are now repaired on every save, not just
  when it is created.** A config that had become world-readable by any route
  stayed that way, with your API key in it. Saves are also atomic now: an
  interrupted write can no longer destroy your license keys and API key together.
  On Unix the file is always restored to owner-only.

### Added

- **`draft --demo`, a complete run that needs nothing from you.** The download is a
  single binary, so before this you had to supply a specification and its filed
  claims before the tool would do anything at all. The walkthrough specification
  the published lessons use is now built in: `continuation-drafter draft --demo`
  drafts against it from any directory. It never counts against any allowance.
- **`models` now tells you what this machine can run**, instead of only what you
  have configured. It reports how much memory you have, whether Ollama is
  reachable, and which measured model fits with room to spare, saying whether you
  already have it or need to pull it. Where memory cannot be detected it says so
  rather than guessing, and it states plainly that the best local model still
  scores materially below a remote one.

- **`export`, which writes your drafted claims to a Word document.** Claims come
  out of this tool as text, and the work continues in a word processor, so
  `export --draft claims.txt --out claims.docx` gives you a `.docx` that opens in
  Word, Pages or LibreOffice. It also reads a `draft --json` run straight off a
  pipe, so drafting and exporting are one command. **Your claim numbering is
  preserved exactly as drafted and never renumbered**, since a continuation's
  claims are commonly numbered on from the parent. The file is written owner-only
  (mode 0600) because it holds client claim language, and it will not overwrite an
  existing file unless you pass `--force`, so re-running the command cannot destroy
  edits you made in Word. The maturity notice is written inside the document, where
  it is visible to whoever opens the file later. Free, and not license-gated.
- **LaTeX export**, for drafters who keep matter documents that way:
  `export --draft claims.txt --out claims.tex`. The format follows the output
  extension, so you do not have to say it twice; pass `--format` to override.
- **License renewal, for paid subscriptions only.** So that you activate a license
  once and never handle a key again, the binary fetches a replacement when the
  current one is close to expiring: roughly once a month, on launch, not on a
  timer. It sends the license key and nothing else, and carries no specification
  text, no matter identifiers and no usage data. Set `CD_NO_LICENSE_RENEWAL=1` to
  switch it off entirely; a license that is never renewed simply works until it
  expires, and the tool keeps working normally if the renewal cannot be reached.
  **Without a paid license the binary makes no such call at all.**
- **A dependency and standard-library vulnerability scan now runs on every change, and
  again when a release is built.** The second one is the half that reaches you: the
  release pipeline resolves its Go toolchain fresh when it runs, so the standard library
  compiled into a published binary is not necessarily the one that was scanned when the
  change was reviewed. The scan runs before anything is published, so a release stops
  rather than shipping a binary built from an unscanned standard library.
- A warning if a build's embedded license key is malformed, so a broken build says
  so instead of quietly behaving as unlicensed.
- **A `See also` line at the end of the suggestions**, pointing at the
  documentation site, so a pointer to something worth reading does not have to
  pretend to be a command you can run.
- **Every command now tells you what to do next, in prose as well as in `--json`.**
  Previously the suggestions existed only under `--json`, so running the tool
  normally showed none at all, and `version` showed none either way. Each
  suggestion now carries a reason, a priority, and where one exists a command you
  can copy and run. **Failures carry them too**: if a run fails because Ollama is
  not running, or a key is missing, or the output was cut off, the error now comes
  with the specific thing to try rather than only the message.

### Fixed

- **The local web interface now tells you what to do when a drafting run fails.**
  A run that failed because a model was missing or the provider was unreachable
  showed the raw error and nothing else, while the same failure at the command
  line printed a full set of recovery steps. Progress and results arrive over a
  stream rather than as an ordinary reply, and the recovery steps were only ever
  attached to ordinary replies. The steps a finished run suggests are now shown
  too; before, the panel kept showing the advice from the moment the run started.
- **A mistyped flag or command now points you at the flag list instead of
  suggesting a drafting run.** `draft --xyz`, an unknown command, a bad numeric
  value and a missing required flag all fell through to generic advice whose
  first suggestion was to run the tool against its own test fixture.
- **Running without choosing a model now tells you to pick a model.** The
  first error most new installs hit ("no drafting model specified") was answered
  with "Start Ollama, or point at a running one", because the error's own help
  text mentions Ollama by name. Starting a server does not choose a model; the
  advice now lists what is reachable and says how to set a default.
- **A web page reconnecting to a finished run is no longer told to change
  models.** Results are held for a few minutes after a run completes; a page
  that came back later saw "job not found" answered with model advice. It now
  says the run has expired and to start it again.
- **A model the provider does not have is no longer reported as the provider
  being down.** Asking for a model that is not pulled locally suggested starting
  Ollama, which was already running. It now suggests listing what is reachable
  and pulling the model.
- **Suggested commands now work on a downloaded copy of the tool.** Several
  suggestions named `open`, which exists only on macOS, or pointed at files that
  are only present if you built the tool from source. The download is a single
  binary and carries neither. Suggestions that name a document now give its
  address, and the ones that use the bundled example appear only when that
  example is actually present.
- **A drafted claim no longer ends in a stray `---`.** Models separate groups of
  claims with a horizontal rule, and the rule was being kept as part of the claim
  before it. It reached the exported Word document, and the critique and scoring
  passes read it as if it were claim language, so an unpredictable handful of
  claims in every run needed the same manual deletion.
- **The local web interface no longer preselects a model your machine cannot
  run.** It picked whichever installed model had the most parameters, with no
  reference to how much memory you have, so on a machine holding a large model
  library the first click could only fail. It now prefers the strongest model
  whose weights fit in memory. Where memory cannot be detected it does not filter
  at all, which is the same honest-unknown rule `models` follows.

### Changed

- **BREAKING for `--json` consumers: `next_steps` is now an array of objects, not
  an array of strings.** Each entry is
  `{action, command?, priority, reason, timing?}`. If you parse `next_steps` as
  strings, read `.action` instead. Nothing else in the envelope changed, and
  `data` and `notice` are untouched.
- **`upgrade` now tells you there is nothing to upgrade to, instead of opening a broken
  page.** The command opened a payment link that returned an access-denied error, and
  always would have. There is no paid tier to buy yet; every feature is available in the
  build you have, and no license key changes that. The same applies to the Upgrade button
  in the local web interface, which now says the link is not configured rather than
  opening the error page.
- **The startup banner no longer names a scoring criterion that does not exist.**
  It read "scores claim drafting quality (form, support, definiteness, craft)".
  There is no `form` criterion, and the list also left out one of the criteria
  that can veto a claim outright. It now says what the tool scores against rather
  than naming a partial and partly invented list.

- **License tiers collapsed to a single `pro` tier.** The earlier set (`panel`,
  `export`, `batch`, `history`, and the domain packs) was a guess at which axis to
  price before any of it had been sold. Notably, `panel` is gone: the multi-model
  panel remains free, because this project's own testing shows a panel score
  separates only gross differences and cannot rank near-equal drafts, and charging
  for it would imply otherwise. Drafting and critique remain free.
- **Corrected how this documentation describes API-key handling.** It said keys
  came from the environment only. In fact the key is read from the environment
  first and otherwise from `~/.continuation-drafter/config.json`, which the binary
  creates owner-readable and which the web UI can write for you. The environment
  always wins. Never a command-line flag and never a log.

## [0.1.0] - 2026-08-05

**First release.** The binary is published to
[`patent-continuation-public`](https://github.com/Obviously-Not/patent-continuation-public);
the source stays private. All inference runs locally by default, so nothing
leaves your machine unless you point the tool at a remote endpoint yourself.

A `0.x` version on purpose. This is R&D-grade drafting input for a licensed
practitioner, not a finished product, and the limitations below are the reason
rather than boilerplate. Read them before using output for anything real.

### Added

- Go implementation of the full drafting pipeline: `draft` (spec analysis,
  target extraction, drafting, and a verify-and-revise loop), `critique`
  (cross-family critic that flags per-claim defects), `judge` (claim-quality
  rubric with spec-anchor validation), `panel` (multi-model scoring), plus
  `models`, `version`, `license`, `activate`, and `serve`.
- A local web UI on `localhost:9473`, served by the binary itself with no build
  step. HTML and CSS are embedded in the binary.
- A provider layer covering local Ollama and any OpenAI-compatible remote
  endpoint. Keys resolve from the environment or a mode-0600 config file, never
  from a flag and never from a tracked file.
- Offline Ed25519 license verification supporting multiple keys and capability
  tiers.

### Known limitations

- **R&D-grade, not filing-ready.** The pipeline drafts real, well-formed,
  spec-grounded continuation claims, but a single AI judge cannot reliably rank
  drafters. Only the multi-model panel is stable, and even it separates gross
  differences rather than near-equals. Treat every output as drafting input for
  a licensed practitioner exercising independent professional judgment, never as
  a legal determination.
- **License tiers are reported, not enforced.** Verification and reporting are
  implemented; feature gating is deferred by owner decision, so all capabilities
  are available regardless of tier. Release builds DO carry the license public
  key, since v0.1.1 on 2026-08-18, so the deferral is a policy choice and no longer
  also a build-time gap.
- **No coverage metric.** The embedding-based coverage map from the originating
  experiment was not ported. This is a named, accepted gap.
- Model choice matters more than usual, because a specification must fit inside
  the model's context window. Read [docs/models.md](docs/models.md) before
  choosing one for real work.
