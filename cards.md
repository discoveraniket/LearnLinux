# cards.md — Agent-Guided Spaced Repetition Deck

> **How We Review Together (3–8 min/day):**
> 1. The agent picks due cards (`next <= today`) plus 1–2 interleaved older cards.
> 2. The agent shows **only the Prompt**—never the answer.
> 3. You **physically type** the command in your terminal (or explain the mental model in 1–2 lines).
> 4. If recalled cleanly without looking it up, the card advances (`1d → 3d → 7d → 14d → 30d`). If missed or hesitated, it resets to `1d`.
> 5. **Organic Capture Rule:** Whenever you look up a command or flag twice in real work or drills, add a new card below.

---

## Active Deck

### Card 001 — List all files including hidden ones with details
- **Type:** Procedural (type in terminal)
- **Tags:** `phase-1`, `navigation`
- **Status:** `learning` | **Interval:** `3d` | **Next Review:** `2026-12-15`
<details>
<summary>Answer & Standard Practice</summary>

`ls -la` (or `ls -la --color=auto`)
- **Chunking:** `ls` (list) + `-l` (long format) + `-a` (all, including `.` dotfiles).

</details>

---

### Card 002 — Print current absolute directory path
- **Type:** Procedural (type in terminal)
- **Tags:** `phase-1`, `navigation`
- **Status:** `learning` | **Interval:** `1d` | **Next Review:** `2026-12-13`
<details>
<summary>Answer & Standard Practice</summary>

`pwd` (Print Working Directory)

</details>

---

### Card 003 — Consult the official manual for any command
- **Type:** Procedural + Principle
- **Tags:** `phase-1`, `manuals`
- **Status:** `new` | **Interval:** `1d` | **Next Review:** `2026-12-12`
- **Prompt:** What is the standard command to open the official manual page for `ls`, and what key quits it?
<details>
<summary>Answer & Standard Practice</summary>

`man ls` (press `q` to quit; `/word` to search inside the manual).

</details>

---

## Organic Capture Inbox
*(Add new friction points here during the last 2 minutes of a session, then promote them to active cards.)*
- *(Empty)*
