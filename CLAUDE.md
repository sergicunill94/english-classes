# English classes (face-to-face)

Teacher-only page for Sergi's face-to-face English classes. Separate from the online classes page (`english-martin`): no student screen, no exercises (the students work with their coursebook).

- Hosted on GitHub Pages from `main` (root). A push is live in about a minute.
- One file: `index.html` (HTML, CSS and JS). The classes are in the `CLASSES` array at the top of the script (`id`, `name`, `color`, `img` = OpenMoji codes).
- **Vocabulary bank** (the only feature for now): one per class. Sergi adds words in class from the page (class date, English, Català). Words are grouped by class date, newest first. Each word is a flashcard: English on the front, Catalan on the back (click or Enter to turn it over; "Show Català" turns them all). Edit ✎ and delete ✕ on each card.
- Words are saved online in Firebase (project `english-martin`, the same database as the online classes): `rooms/<code>/vocab/<class id>/<word id>` = `{d, en, ca, t}`. The code (32 characters; the rules need 24 or more) comes from Sergi's private link `?c=<code>`, is remembered in `localStorage` (`room`) and is **never written in this repo**. Without the code the page works only locally. A copy of every class is also kept in `localStorage` (`vocab/<class id>`); on the first connection, words that are only local are uploaded. The header shows "Saved online" / "Only on this computer".
- "Download backup" saves a JSON file with every class; "Import backup" adds the words that are missing (it never deletes).
- Style: the same look as the online classes page (Lexend, Lilita One titles, teal header, big type, Zoom − +). Keep it simple and readable on a projector.

## Rules
- **This repository is public.** Only the students' first names. No surnames, ages, schools, photos or other personal data, and never the words of a real class (they stay in the browser and in the backups, which are not committed).
- Never write the coursebook's name, page numbers or texts here (not in commit messages either).
- Nothing with copyright: OpenMoji, own SVG drawings, or Unsplash photos with credit.
- Test before saying it is done: open `index.html` with `file://` or a local server and check the console has no errors.
- Commit as `git -c user.name="Sergi Cunill" -c user.email="sergicunill94@users.noreply.github.com" commit`.
