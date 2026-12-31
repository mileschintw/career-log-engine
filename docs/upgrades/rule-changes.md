# Rule changes by release

What each release changed in how the agent writes entries and outputs, and in what it does on its own. The upgrade mode's `plan` prints the lines of every release after the Log's own as `rule:` lines, and the agent compares them with the user's own rules ([upgrade.md](../../skills/career-log/modes/upgrade.md), step 4). The list starts at 0.4.2.

One section per release, newest first; one line of the file per change: what it covers, in bold, then what the Engine does from that release on, and what it did before.

## 0.4.2

- **Small pull requests in an entry:** a pull request, release or phase that brought no decision, number or story keeps one item in a `Small merges:` line, and no other detail. Before, it could have its own line with its details.
- **Logging a small merge:** it gets no line of its own; the next log on that project lists what was merged since the last one and puts the small ones in one line. Before, each logged milestone got a line.
- **Stories in an entry:** each is told once, in the section it fits best; *Likely questions* holds the question, a one-sentence answer and the section with the facts. Before, a story could stand in several sections, with a full answer under *Likely questions*.
- **Statements that time changes in an entry** ("not started", "still open", a growing count): consolidate looks them up again and rewrites them. Before, they stayed as written.
- **The template's comments in an entry:** a filled section loses them at consolidate. Before, they stayed.
- **Starter code on a resume:** a gain over starter code or a naive version stays off the page and is kept for interviews. Before, it could be a bullet.
- **Bullets per feature on a resume:** one feature takes one or two, however much its entry holds. Before, a feature had no limit of its own.
- **Status on a resume:** a linked pull request is not called merged, and is called open while it is. Before, no rule said so.
- **Public profiles** (LinkedIn, a portfolio page): shorter than the resume, with one lead topic and one line per other project. Before, they had no rule of their own.
- **A corrected fact:** the agent looks for the old value in saved resumes and reports and lists the files that still print it; it changes them only when asked. Before, it did not look in every mode.
- **A resume behind its entries:** the reminder comes back once a week. Before, it came once.
- **Audit:** it offers to clean up entries that hold more than outputs use. Before, it did not.
