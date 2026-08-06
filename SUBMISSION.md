## Summary

This PR contains my time-boxed implementation of the Note Board challenge.

I completed the project foundation, API integration, note loading and display, safe rich-text rendering, reusable ordering logic, and related unit tests.

Some required functionality remains incomplete. 

---

## What I built

### Project foundation

- Reviewed the challenge requirements and existing scaffold.
- Created a feature branch in my fork.
- Kept the implementation inside `src/note-board/`.

### TypeScript domain types

Added shared types for:

- `Note`
- `NotesApi`
- Note updates
- Shared Lit context values

These types ensure that the API client and Lit components use the same note structure.

### API client

Implemented an API client supporting:

- `GET /api/notes`
- `POST /api/notes`
- `PATCH /api/notes/:id`
- `DELETE /api/notes/:id`

The client checks `response.ok`, reads API error messages, and converts failed HTTP responses into normal JavaScript errors.

### Note loading

Created the main `<note-board>` component.

It currently supports:

- Loading notes from the mock API
- Sorting notes by their `order` value
- Loading state
- Empty state
- Error state
- Retry button
- Rendering the returned notes

### Note display

Created a reusable `<note-card>` component.

It supports:

- Displaying the note title
- Displaying stored rich-text content
- Sanitizing note HTML before rendering
- Basic layout and long-content handling

### HTML sanitization

Used DOMPurify to sanitize note HTML before passing it to Lit's `unsafeHTML` directive.

Added tests confirming that:

- Normal rich-text formatting remains
- Script elements are removed
- Dangerous event attributes are removed

### Ordering logic

Added reusable functions for:

- Sorting notes by their stored order
- Moving a note between array positions
- Reassigning sequential order values

Added unit tests confirming that:

- Notes are moved correctly
- New order values are sequential
- The original notes array is not mutated

### Shared context

Created a typed Lit context for sharing note state and actions between the board and child note cards.

The complete create, edit, and delete context flow was fully integrated and verified before to be working.

---

## What I skipped or did not complete

The following required functionality remains incomplete:

- Drag-and-drop note reordering
- Persisting reordered note values through the API
- Mutation-specific retry behaviour
- Full end-to-end test
- Final accessibility review
- Final responsive-layout review
- Final production build verification

---

## Library choices

### Rich-text editing: TipTap

TipTap was selected because it is already included in the scaffold and provides structured rich-text editing with HTML output.

I started preparing the editing flow, but the complete TipTap integration was not finished and verified before submission.

### Drag-and-drop: SortableJS

SortableJS was selected because it is already included in the scaffold and provides straightforward list reordering.

I implemented and tested the underlying array-reordering logic, but did not connect SortableJS to the user interface before the time limit.

### Sanitization: DOMPurify

DOMPurify is used to clean stored rich-text HTML before rendering it.

This prevents unsafe content such as scripts and inline event handlers from being executed.

### Async loading: `@lit/task`

`@lit/task` is used for initial note loading because it provides clear initial, pending, complete, and error states without requiring several separate loading flags.

### Shared state: `@lit/context`

A typed Lit context was created so the board can own note state while note cards consume shared state and actions.

The full mutation flow was not completed.

---

## Tradeoffs made under time pressure

- Prioritized a working note-loading and display flow over partially working drag-and-drop.
- Created and tested pure helper functions before connecting complex UI behaviour.
- Used minimal component styling instead of spending time on visual polish.
- Kept API logic separate from the Lit components.
- Submitted incomplete but understandable code rather than adding untested functionality.
- Did not attempt optimistic UI updates or advanced error recovery.
- Did not add bonus features because the minimum requirements were not yet complete.

---



## Time log

| Start | End | Duration | Work completed |
|---|---|---:|---|
| 13:30 | 14:30 | 1 hour | Project initialization, repository review, and implementation planning |
| 14:30 | 15:00 | 30 minutes | Added note domain types |
| 15:10 | 15:45 | 35 minutes | Added the notes API client |
| 16:10 | 16:22 | 12 minutes | Added HTML sanitization and related tests |
| 16:25 | 17:00 | 35 minutes | Added note ordering functions and tests |
| 17:00 | 17:50 | 50 minutes | Created the Note Board and displayed API notes |
| 17:55 | 18:30 | 35 minutes | Created the Note Card component and started the editing flow |
| 18:30 | 19:00 | 30 minutes | Wired the editing,deleting and new notes functionality to the note board

**Total active time: 4 hours 47 minutes**

Breaks between the listed sessions are not included.

---

## How to run locally

Clone the fork and install dependencies:

```bash
npm install

npm run dev
