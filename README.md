# Mock Trial Hub: State v. Alli

A one-file website (`index.html`) for the Mini-Mock Trial *State v. Alli*. Each student opens the page for the role they were assigned and sees only what they need. No server, accounts or build step.

## Publish on GitHub Pages
1. Create a repository and upload `index.html` and `.nojekyll` (this README is optional).
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. Your site is at `https://<user>.github.io/<repo>/`.

## Assigning roles
Open **Teacher links** (top bar, or `#teacher`). Every role has a Copy link button that opens straight to that student's page. Paste the link into Google Classroom or an assignment.

| Role | What the student gets |
|---|---|
| Witness (6) | Their statement, facts they know, a reminder to memorize the statement (it cannot be brought to the stand), rules for witnesses, a box for details they invent |
| Attorney: opening | The manual's fill-in script, a required preview of all six witnesses and what to look for in each, draft box |
| Attorney: direct (6) | Direct rules and question starters, the witness statement, six question boxes (students write their own questions) |
| Attorney: cross (6) | Cross rules including “every question must be leading,” the statement, six question boxes (students write their own questions) |
| Attorney: closing | The manual's closing script, burden of proof, a required review of all six witnesses, draft box |
| Teacher as judge | No student judge role. The teacher page has a judge’s guide: opening script, witness oath, all 11 steps, jury selection questions, ruling on objections, jury instructions |
| Juror | Juror biography, prosecution and defense observation sheets with believability ratings, instructions |

Every page also shows the case facts, the objection rules and where that role fits in the order of trial. Typed notes save in the student's own browser (same device, same address).

## Preparation students turn in
Every role page ends with **Preparation to turn in**: required questions for that role (4 to 10 per page), a name box, and a progress count. Each question has a minimum length, and it shows a check mark once the student has written enough. The student clicks **Download my prep document (Word)** and submits the .docx to Google Classroom. The document shows their name, the date, the role, "Preparation completed: X of Y," each question with their answer, and their filled-in opening or closing script. **Copy as text** is the backup if downloads are blocked.

Question counts: witness 5, opening 10, closing 10, direct 10, cross 10, juror 5. Jurors also need at least 8 juror biography fields. Edit the questions in `index.html` (search for `prepSection(`).

## Source
Facts, witness statements, jury instructions and procedure come from the Learning Law and Democracy Foundation Mini-Mock Trial Manual (teachingcivics.org), reprinted for classroom use with permission. The manual's PDFs were scanned, so the text was read by OCR and checked against the page images.

Sections tagged **Added tip** were written for this site. The question ideas and cross-examination angles were removed from the student pages so students write their own. A teacher-only copy is in `State-v-Alli-Teacher-Question-Key.md`, which is not part of this zip.
