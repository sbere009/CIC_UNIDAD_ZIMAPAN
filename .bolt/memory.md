# Project memory

## Product intent & audience

- App is an exam/quiz management system in Spanish: module management, question bank editor, student exam-taking, and printable/PDF result receipt.
- Users: educators/admins managing modules and questions; students taking exams.

## Brand personality & voice

- UI language is Spanish.
- Production-quality, polished, non-cookie-cutter design.

## Visual design & UX direction

- Built with Vite + React (JSX), Tailwind CSS, Lucide React icons.
- Path alias `@/` maps to `src/`.
- Módulos tab: card grid for added modules; each card has an edit button.
- Module form toggles between create and edit modes with save/cancel actions.
- Question editor includes optional image upload with preview and remove control.
- Images appear in both the student exam view and the printable/PDF result receipt.

## Decisions, constraints & rationale

- Modules have fields: nombre, profesor, descripción; modules contain questions.
- Editing a module preserves existing questions; only name, professor, and description are updated.
- Questions support an optional single image field.
- Images persisted client-side via `localStorage` alongside the question data (base64).
- Accepted image formats: JPG, PNG, WEBP; max size 2 MB.
- No extra UI/icon/theme packages beyond built-in stack unless explicitly requested.

## Open questions & assumptions

- Storage is local-only (localStorage); no backend persistence assumed.
- Assumed one image per question; multi-image support not confirmed.
- No explicit user authentication or multi-device sync observed yet.