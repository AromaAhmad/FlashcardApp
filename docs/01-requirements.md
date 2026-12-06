FlashcardApp — Requirements Specification
Document: docs/01-requirements.md
Project: FlashcardApp
Platform: Android
Primary technology: Kotlin and Jetpack Compose
Product direction: An Anki-style, offline-first flashcard application using spaced repetition
Status: Draft — review before implementation
1. Purpose
FlashcardApp aims to provide an Android application for creating, organizing, and studying flashcards through spaced repetition. The project will be developed through a complete software lifecycle: requirements, system design, implementation, testing, CI/CD, release, and maintenance.

The project is intended to demonstrate more than basic CRUD operations. Important engineering areas include scheduling algorithms (SM-2 initially, with FSRS considered later), review-queue logic, local data storage, synchronization planning, and performance with large collections of cards.
2. Product goals
1. Let users create and organize decks and flashcards.
2. Let users study cards in focused review sessions.
3. Schedule reviews using the SM-2 algorithm.
4. Support useful studying without an internet connection.
5. Provide starter decks for DSA, Operating Systems, and DBMS.
6. Allow users to create cards quickly from pasted term - definition text.
7. Establish a maintainable foundation for future synchronization and richer import formats.
3. User personas
These personas represent example target users and should be validated as the product develops.
Persona 1 — Computer science student
- Goal: Prepare for exams by reviewing technical concepts regularly.
- Needs: Subject-based decks, quick reviews, and a way to focus on cards due for review.
- Pain points: Large syllabi, forgetting previously studied topics, and limited study time.
- Relevant features: Deck management, seed decks, study sessions, and SM-2 scheduling.
Persona 2 — Student with limited daily study time
- Goal: Make progress in short study periods, such as 15 minutes a day.
- Needs: A clear due-card queue, simple rating controls, and fast navigation between cards.
- Pain points: Complicated workflows and not knowing what to review next.
- Relevant features: Daily limits, review queue, and Again / Hard / Good / Easy ratings.
Persona 3 — Self-directed learner
- Goal: Build a personal knowledge collection across multiple topics.
- Needs: Create and organize custom decks, add cards quickly, and study without depending on a network connection.
- Pain points: Manual card creation can be slow; internet access may not always be available.
- Relevant features: Deck and card CRUD, offline-first operation, and paste-text import.
4. User stories and acceptance criteria
The following stories cover the product capabilities in the roadmap. Items planned for later releases are explicitly marked.
US-01 — Create a deck
As a learner, I want to create a deck so that I can organize flashcards by subject.

Acceptance criteria:
- The user can enter a deck name and create it.
- The new deck appears in the deck list.
- The deck remains available after the app is closed and reopened.
- Empty or invalid deck names are rejected with a clear message.
US-02 — Edit and delete a deck
As a learner, I want to rename or delete a deck so that I can keep my study collection organized.

Acceptance criteria:
- The user can edit a deck's name.
- The user can request deletion of a deck.
- The app asks for confirmation before a destructive deletion.
- The resulting deck list reflects the completed operation.
US-03 — Create a flashcard
As a learner, I want to add a question and answer to a deck so that I can study my own material.

Acceptance criteria:
- A card can be created with a front and a back.
- The card is associated with the selected deck.
- Required fields are validated.
- The card is still present after restarting the app.
US-04 — Edit and delete a flashcard
As a learner, I want to edit or delete a card so that I can correct or remove study material.

Acceptance criteria:
- The user can update a card's front and back.
- The user can delete a card after confirmation.
- Changes are reflected in the relevant deck.
- Deleted cards do not appear in future review queues.
US-05 — Study a deck
As a learner, I want to start a study session so that I can review cards in my deck.

Acceptance criteria:
- The user can start a session for a selected deck.
- The app displays the card question/front first.
- The user can reveal the answer/back.
- The user can rate the revealed card as Again, Hard, Good, or Easy.
- The session proceeds to the next eligible card until the session is complete or the user exits.
US-06 — Schedule reviews
As a learner, I want my review dates to be scheduled automatically so that I can revisit cards at appropriate intervals.

Acceptance criteria:
- The MVP uses the SM-2 scheduler.
- A review rating updates the card's scheduling data.
- The scheduler determines the card's next due time/date.
- Cards not yet due are not incorrectly presented as due reviews.
- Scheduling behavior is covered by unit tests before release.
US-07 — Set daily study limits
As a learner, I want daily limits so that my review workload stays manageable.

Acceptance criteria:
- The app supports daily limits for the study queue as defined during system design.
- The study session respects the configured limits.
- The user can see when the applicable daily limit has been reached.
US-08 — Use the app offline
As a learner, I want to use the core app without an internet connection so that I can study anywhere.

Acceptance criteria:
- The user can view existing decks and cards offline.
- The user can create, edit, and delete local decks and cards offline.
- The user can complete study sessions offline.
- Local changes remain available after restarting the app.
- Core local workflows do not require a network connection.
US-09 — Start with built-in decks
As a computer science student, I want starter decks for DSA, Operating Systems, and DBMS so that I can begin studying without creating every card myself.

Acceptance criteria:
- The app provides seed decks for DSA, OS, and DBMS.
- Seed content is available locally.
- A user can open and study a seed deck.
- Seed data setup does not create duplicate copies every time the app starts.
US-10 — Create cards from pasted text
As a learner, I want to paste text in term - definition format so that I can create multiple flashcards faster.

Acceptance criteria:
- The user can paste text into an import interface.
- The MVP recognizes the documented term - definition line format.
- The app previews or validates parsed cards before saving.
- Invalid or empty lines are reported clearly and do not silently become incorrect cards.
- The user can confirm the import.
US-11 — Import documents (planned for Sprint 5)
As a learner, I want to import a DOCX or text-based PDF so that I can turn existing notes into study material.

Acceptance criteria for the later feature:
- The user can select a supported DOCX or text-based PDF.
- Extracted content is shown for review before cards are saved.
- The user can correct or reject extracted content.
- Unsupported or unreadable files produce a clear error.
US-12 — Synchronize across devices (planned for Sprint 4)
As a learner, I want my account's study data to synchronize so that I can access it on more than one device.

Acceptance criteria for the later feature:
- The user can authenticate using the supported Firebase authentication flow.
- The app can synchronize supported user data with the remote service.
- The app communicates synchronization status and failures.
- Conflict handling and offline changes are defined in the system-design phase before synchronization is implemented.
5. Functional requirements
ID	Requirement	Priority / release
FR-01	Create, read, update, and delete decks	MVP
FR-02	Create, read, update, and delete flashcards	MVP
FR-03	Associate each flashcard with a deck	MVP
FR-04	Start and complete study sessions	MVP
FR-05	Reveal the answer after showing the question	MVP
FR-06	Record Again, Hard, Good, and Easy ratings	MVP
FR-07	Schedule reviews using SM-2	MVP
FR-08	Enforce configurable daily study limits	MVP
FR-09	Provide local seed decks for DSA, OS, and DBMS	MVP
FR-10	Import cards from pasted term - definition text	MVP
FR-11	Support core workflows without internet access	MVP
FR-12	Authenticate users and synchronize data with Firebase	Sprint 4
FR-13	Import DOCX and text-based PDF with a review screen	Sprint 5
FR-14	Support OCR, .apkg, CSV import, and AI card generation	After Sprint 5
FR-15	Provide statistics and a study heatmap	After Sprint 5
FR-16	Consider FSRS as an alternative scheduler	Later release


6. Non-functional requirements
These are measurable targets from the project roadmap. They must be verified through testing and measurement rather than assumed to be achieved.
ID	Requirement	Target
NFR-01	Offline-first operation	Core app workflows must work without internet access.
NFR-02	Study-screen responsiveness	With 50,000 cards, loading/navigating to the next card should take less than 100 ms.
NFR-03	Cold-start performance	App cold start should take less than 2 seconds.
NFR-04	Reliability	Crash-free sessions should be greater than 99%.


7. MVP scope
The MVP is the smallest useful version that supports creating and studying flashcards with local spaced repetition.
Included in MVP
- Deck and card CRUD.
- Study sessions.
- Four review ratings: Again, Hard, Good, and Easy.
- SM-2 scheduler and daily limits.
- Seed decks for DSA, OS, and DBMS.
- Paste-text import using term - definition.
- Offline-first core workflows.
Planned after the MVP
Feature	Planned timing
Firebase authentication and synchronization	Sprint 4
DOCX and text-based PDF import with review screen	Sprint 5
OCR, .apkg import, CSV import, and AI card generation	After Sprint 5
Statistics and heatmap	After Sprint 5
FSRS scheduler	Later release


8. Out of scope for the MVP
The following are intentionally excluded from the initial MVP:
- Firebase authentication and cloud synchronization.
- DOCX and text-based PDF import.
- OCR.
- .apkg and CSV import.
- AI-generated flashcards.
- Statistics and heatmap.
- FSRS as the initial scheduling algorithm.
These features may be considered in later releases according to the roadmap.
9. Assumptions and decisions to confirm
The roadmap establishes the feature scope and performance targets, but does not specify every product detail. The following decisions must be confirmed during requirements review or system design rather than silently assumed:
- Whether daily limits apply separately to new cards and review cards.
- The exact meaning of a study day and how due times handle time zones.
- Whether deleting a deck permanently deletes its cards.
- The exact paste-text parsing rules for whitespace, separators, and malformed lines.
- The initial seed-deck content and licensing/source.
- The synchronization conflict-resolution policy for the later Firebase phase.
- The minimum Android version and supported device range.
10. Definition of done for this document
- [ ] Review the personas and confirm they represent intended users.
- [ ] Review the 12 user stories and their acceptance criteria.
- [ ] Confirm MVP and later-release scope.
- [ ] Confirm the four measurable non-functional targets.
- [ ] Resolve or explicitly defer the open decisions above.
- [ ] Commit this document to the repository as docs/01-requirements.md.
Source alignment: This draft follows the Phase 1 requirements and suggested MVP scope in Flashcard App: Software Engineering Roadmap (pages 1–2). Detailed acceptance criteria and the open-decision list are elaborations for review; they are not presented as pre-existing decisions from the roadmap.
